# Práctica 01 — Servidor FTP con vsftpd

En las transcripciones, la línea verde con el símbolo `$` representa el comando escrito. La respuesta aparece a continuación, en gris; los errores, en rojo. Las líneas largas o repetitivas de la salida se abrevian con `…`.

Escenario de la práctica:

| Equipo | IP (red solo-anfitrión) | Papel |
|---|---|---|
| Equipo anfitrión | `192.168.56.1` | Cliente FTP (FileZilla) |
| Máquina virtual Linux Mint | `192.168.56.101` | Servidor FTP (`vsftpd`) y también cliente de consola (`ftp`) |

## Parte 1: El protocolo FTP

### 1. Dos canales: control y datos

FTP (*File Transfer Protocol*) usa **dos conexiones TCP** separadas:

- **Canal de control** (puerto **21** del servidor): se abre al conectar y dura toda la sesión. Por él viajan los comandos (`USER`, `PASS`, `LIST`, `RETR`…) y las respuestas del servidor, que son un código de tres cifras más un texto.
- **Canal de datos**: se abre y se cierra para **cada** transferencia (un listado de directorio, una subida, una descarga).

> FTP envía todo **en texto plano**, contraseña incluida. Cualquiera que capture el tráfico puede leerla. Por eso se usa solo en redes de confianza, o se sustituye por **FTPS** (FTP sobre TLS) o **SFTP** (transferencia sobre SSH, puerto 22).

### 2. Modo activo y modo pasivo

La diferencia está en **quién abre el canal de datos**:

![Esquema del modo activo y el modo pasivo de FTP](imagenes/ftp-modo-activo-pasivo.png)

| | Modo activo | Modo pasivo |
|---|---|---|
| Quién anuncia el puerto | El **cliente**, con `PORT` | El **servidor**, con la respuesta `227` |
| Quién abre la conexión de datos | El **servidor**, desde su puerto 20 | El **cliente**, hacia un puerto alto del servidor |
| Qué puertos hay que abrir | En el cliente: un puerto alto de **entrada** | En el servidor: el **rango pasivo** (aquí 40000-40100) |

El puerto viaja codificado como dos números: **puerto = primero × 256 + segundo**.

- Activo: `PORT 192,168,56,1,195,80` → el cliente espera en 195 × 256 + 80 = **50000**.
- Pasivo: `227 Entering Passive Mode (192,168,56,101,156,64)` → el servidor espera en 156 × 256 + 64 = **40000**.

Normalmente se usa el **modo pasivo**. En el modo activo es el servidor quien intenta entrar en el cliente, y el cortafuegos o el router (NAT) del cliente suelen bloquear esa conexión. En el modo pasivo todas las conexiones salen del cliente, y solo hay que abrir puertos en el servidor, que es el equipo que administramos.

## Parte 2: Preparar la máquina virtual

### 1. Añadir un segundo adaptador de red

La máquina ya tiene un adaptador **NAT** para salir a Internet, pero desde el anfitrión no se puede llegar a ella por esa red. Añadimos un adaptador **solo-anfitrión**, una red privada entre el anfitrión y las máquinas virtuales.

Primero, en **Archivo → Herramientas → Red** (pestaña *Redes solo-anfitrión*), comprobamos que existe la red `vboxnet0`. Si no existe, se crea con **Crear**. El anfitrión tiene la IP `192.168.56.1` y el servidor DHCP está habilitado, así que la máquina virtual recibirá una IP automáticamente.

![Red solo-anfitrión vboxnet0 en VirtualBox](imagenes/virtualbox-red-solo-anfitrion.png)

Después, con la máquina apagada, vamos a **Configuración → Red → Adaptador 2**, marcamos *Habilitar adaptador de red*, elegimos **Adaptador sólo anfitrión** y seleccionamos el nombre de la red (`vboxnet0`).

![Adaptador 2 conectado a la red solo-anfitrión vboxnet0](imagenes/virtualbox-adaptador-2.png)

### 2. Comprobar las interfaces de red

Arrancamos la máquina y listamos las interfaces con sus direcciones IPv4:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ ip -4 addr show</span>
1: lo: &lt;LOOPBACK,UP,LOWER_UP&gt; …
    inet 127.0.0.1/8 scope host lo
2: enp0s3: &lt;BROADCAST,MULTICAST,UP,LOWER_UP&gt; … state UP …
    inet 10.0.2.15/24 brd 10.0.2.255 scope global dynamic noprefixroute enp0s3
3: enp0s8: &lt;BROADCAST,MULTICAST,UP,LOWER_UP&gt; … state UP …
    inet <span style="color:#dcdcaa">192.168.56.101</span>/24 brd 192.168.56.255 scope global dynamic noprefixroute enp0s8
4: docker0: &lt;NO-CARRIER,BROADCAST,MULTICAST,UP&gt; … state DOWN …
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0</pre>

| Interfaz | Red | Para qué |
|---|---|---|
| `lo` | Bucle local | La propia máquina (`127.0.0.1`) |
| `enp0s3` | NAT de VirtualBox | Salida a Internet (`apt install`…) |
| `enp0s8` | Solo-anfitrión | **La IP del servidor FTP: `192.168.56.101`** |
| `docker0` | Puente de Docker | No se usa aquí (está `DOWN`) |

## Parte 3: Instalar el servidor vsftpd

### 1. Instalar el paquete

En Linux hay tres servidores FTP habituales: **vsftpd** (*very secure FTP daemon*, el de la paquetería por defecto de Ubuntu/Mint), **proftpd** y **pure-ftpd**. Usamos vsftpd.

Si el nombre del paquete está mal escrito, `apt` no lo encuentra:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ apt install vsftpf</span>
[sudo] contraseña para user:
Leyendo lista de paquetes... Hecho
<span style="color:#f48771">E: No se ha podido localizar el paquete vsftpf</span></pre>

Con el nombre correcto:

```bash
sudo apt install vsftpd
```

> En Linux Mint, `apt` pide la contraseña de `sudo` por sí solo (es un envoltorio del `apt` real). En Ubuntu o Debian hay que escribir `sudo apt …`.

### 2. Habilitar el servicio

vsftpd funciona como un **servicio**: un programa en segundo plano que gestiona `systemd` (ver [Servicios en Linux con systemd](#anexo-servicios-en-linux-con-systemd)). Con `systemctl enable` el servicio arranca automáticamente cada vez que se enciende el servidor. La opción `--now` además lo arranca ya, sin esperar al siguiente reinicio:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ sudo systemctl enable --now vsftpd</span>
Synchronizing state of vsftpd.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable vsftpd</pre>

### 3. Ver el estado del servicio

Si escribimos mal el nombre del servicio, `systemctl` responde que no existe esa unidad:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ systemctl status vsdtpd</span>
<span style="color:#f48771">Unit vsdtpd.service could not be found.</span>
<span style="color:#89d185">$ systemctl status vsftpd</span>
<span style="color:#4ec9b0">●</span> vsftpd.service - vsftpd FTP server
     Loaded: loaded (/usr/lib/systemd/system/vsftpd.service; <span style="color:#4ec9b0">enabled</span>; preset: enabled)
     Active: <span style="color:#4ec9b0">active (running)</span> since Tue 2026-11-03 18:45:41 CET; 1min 16s ago
   Main PID: 2489 (vsftpd)
     CGroup: /system.slice/vsftpd.service
             └─2489 /usr/sbin/vsftpd /etc/vsftpd.conf</pre>

- `enabled`: arrancará en cada inicio del sistema.
- `active (running)`: está funcionando ahora mismo.
- La última línea muestra el proceso y el fichero de configuración que usa: `/etc/vsftpd.conf`.

`systemctl status` abre la salida en un paginador (se sale con `q`). Con `--no-pager` la imprime directamente.

## Parte 4: Usuarios, grupo y permisos

Hay que ser estrictos con quién puede entrar y a qué directorios puede acceder. Creamos un grupo de desarrolladores web, `webdev`, y dos usuarios que serán los únicos con acceso FTP.

### 1. Crear el grupo y los usuarios

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ sudo groupadd webdev</span>
<span style="color:#89d185">$ sudo useradd -m -s /bin/bash -G webdev web1</span>
<span style="color:#89d185">$ sudo useradd -m -s /bin/bash -G webdev web2</span></pre>

| Opción | Qué hace |
|---|---|
| `-m` | Crea la carpeta personal (`/home/web1`). En FTP será la carpeta raíz del usuario |
| `-s /bin/bash` | Asigna una *shell* válida. vsftpd rechaza a los usuarios cuya shell no aparece en `/etc/shells` (por ejemplo, `/usr/sbin/nologin`) |
| `-G webdev` | Añade el usuario al grupo `webdev` como grupo **secundario** |

### 2. Asignar contraseñas

Asignamos las contraseñas `web1` y `web2`. Para escribirlas, la terminal no muestra nada:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ sudo passwd web1</span>
Nueva contraseña:
Vuelva a escribir la nueva contraseña:
passwd: contraseña actualizada correctamente
<span style="color:#89d185">$ sudo passwd web2</span>
…
passwd: contraseña actualizada correctamente</pre>

### 3. Proteger las carpetas personales

Con permisos `750`, el propietario tiene control total, el grupo solo puede leer y entrar, y el resto de usuarios no puede ni entrar. Así `web1` no puede ver los archivos de `web2` (ver [Permisos y `umask` en Linux](#anexo-permisos-y-umask-en-linux)).

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ sudo chmod 750 /home/web1 /home/web2</span>
<span style="color:#89d185">$ id web1</span>
uid=1001(web1) gid=1002(web1) grupos=1002(web1),1001(webdev)
<span style="color:#89d185">$ id web2</span>
uid=1002(web2) gid=1003(web2) grupos=1003(web2),1001(webdev)
<span style="color:#89d185">$ ls -ld /home/web1</span>
<span style="color:#dcdcaa">drwxr-x---</span> 4 web1 web1 4096 nov  3 18:48 <span style="color:#569cd6">/home/web1</span></pre>

- `id` muestra que cada usuario tiene un grupo **principal** con su mismo nombre (`web1`, creado automáticamente) y el grupo **secundario** `webdev`.
- `ls -ld` (la `d` lista la carpeta en sí, no su contenido) confirma `drwxr-x---` = `750`, con `web1` como propietario y grupo.

Como cada usuario es **propietario** de su carpeta personal, puede escribir en ella. Esa carpeta será su raíz en FTP, así que podrá subir archivos.

> El grupo `webdev` sirve para compartir una carpeta común entre los desarrolladores, por ejemplo la del servidor web. Se haría con `sudo chgrp -R webdev /var/www/html` y `sudo chmod -R 2775 /var/www/html`: el grupo puede escribir, y el bit `2` (*setgid*) hace que lo que se cree dentro herede el grupo `webdev`.

## Parte 5: Configurar vsftpd

### 1. Copia de seguridad de la configuración original

Antes de tocar un fichero de configuración, hacemos una copia. Se **copia** (no se renombra), porque vsftpd sigue necesitando `/etc/vsftpd.conf` para arrancar:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.original</span></pre>

Si algo sale mal, se recupera con `sudo cp /etc/vsftpd.conf.original /etc/vsftpd.conf`.

### 2. Editar la configuración

```bash
sudo nano /etc/vsftpd.conf
```

El fichero original tiene muchas opciones comentadas con `#` y su explicación en inglés. Añadimos al **final** el siguiente bloque. vsftpd lee el fichero de arriba abajo, y si una opción aparece dos veces se aplica la última.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#6a9955"># --- Escucha ---</span>
listen=<span style="color:#ce9178">NO</span>
listen_ipv6=<span style="color:#ce9178">YES</span>
<span style="color:#6a9955"># --- Quién entra ---</span>
anonymous_enable=<span style="color:#ce9178">NO</span>
local_enable=<span style="color:#ce9178">YES</span>
userlist_enable=<span style="color:#ce9178">YES</span>
userlist_file=<span style="color:#ce9178">/etc/vsftpd.userlist</span>
userlist_deny=<span style="color:#ce9178">NO</span>
<span style="color:#6a9955"># --- Qué puede hacer ---</span>
write_enable=<span style="color:#ce9178">YES</span>
local_umask=<span style="color:#ce9178">022</span>
<span style="color:#6a9955"># --- Enjaulado ---</span>
chroot_local_user=<span style="color:#ce9178">YES</span>
allow_writeable_chroot=<span style="color:#ce9178">YES</span>
<span style="color:#6a9955"># --- Modos de conexión ---</span>
connect_from_port_20=<span style="color:#ce9178">YES</span>
pasv_enable=<span style="color:#ce9178">YES</span>
pasv_min_port=<span style="color:#ce9178">40000</span>
pasv_max_port=<span style="color:#ce9178">40100</span>
<span style="color:#6a9955"># --- Registro y sistema ---</span>
xferlog_enable=<span style="color:#ce9178">YES</span>
dirmessage_enable=<span style="color:#ce9178">YES</span>
use_localtime=<span style="color:#ce9178">YES</span>
secure_chroot_dir=<span style="color:#ce9178">/var/run/vsftpd/empty</span>
pam_service_name=<span style="color:#ce9178">vsftpd</span></pre>

### 3. Qué hace cada opción

#### Escucha

| Opción | Qué hace |
|---|---|
| `listen=NO` | No abre un *socket* solo para IPv4… |
| `listen_ipv6=YES` | …porque este escucha en IPv6 **y también en IPv4**. Las dos opciones no pueden estar a `YES` a la vez |

En ambos casos vsftpd funciona como servicio independiente (*standalone*), que es como lo arranca `systemctl`.

#### Quién entra

| Opción | Qué hace |
|---|---|
| `anonymous_enable=NO` | Prohíbe el acceso anónimo (usuario `anonymous`/`ftp` sin contraseña) |
| `local_enable=YES` | Permite entrar a los usuarios del sistema (los de `/etc/passwd`) con su contraseña |
| `userlist_enable=YES` | Activa una lista de usuarios… |
| `userlist_file=/etc/vsftpd.userlist` | …guardada en este fichero (un usuario por línea)… |
| `userlist_deny=NO` | …que funciona como **lista blanca**: **solo** entran los usuarios de la lista |

Con `userlist_deny=YES` (el valor por defecto) la lista sería **negra**: entrarían todos menos los de la lista. En los dos casos, vsftpd comprueba la lista **antes** de pedir la contraseña, así que un usuario no autorizado no llega a enviarla.

Resultado: aunque el sistema tenga más usuarios (`user`, `root`…), por FTP solo pueden entrar `web1` y `web2`.

#### Qué puede hacer

| Opción | Qué hace |
|---|---|
| `write_enable=YES` | Permite los comandos que **modifican**: subir (`STOR`), borrar (`DELE`), crear carpetas (`MKD`), renombrar… Sin ella, el FTP es de solo lectura |
| `local_umask=022` | Permisos de lo que se sube: archivos `644` (`rw-r--r--`) y carpetas `755` (`rwxr-xr-x`). El valor por defecto de vsftpd es `077`, que deja los archivos legibles **solo** por su dueño; con `022`, otros usuarios (como el servidor web) pueden leerlos. Ver [el anexo sobre `umask`](#2-umask-los-permisos-por-defecto) |

#### Enjaulado (*chroot*)

`chroot` (*change root*) cambia el directorio raíz que ve un proceso. Con `chroot_local_user=YES`, cuando un usuario entra por FTP, vsftpd lo "encierra" en su carpeta personal: esa carpeta pasa a ser su `/` y no puede subir más arriba.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#6a9955">Sistema de archivos real            Lo que ve web1 por FTP</span>
/
├── etc/                            <span style="color:#f48771">(inaccesible)</span>
├── var/                            <span style="color:#f48771">(inaccesible)</span>
└── home/
    ├── web2/                       <span style="color:#f48771">(inaccesible)</span>
    └── web1/       ──────────►     <span style="color:#dcdcaa">/</span>
        └── index.html              <span style="color:#dcdcaa">/index.html</span></pre>

Lo comprobaremos en la [Parte 6](#4-segundo-intento-sesión-iniciada-y-enjaulada): `pwd` devuelve `/` y `cd /etc` falla. Sin enjaulado, `web1` podría recorrer todo el disco y leer cualquier archivo con permiso de lectura para "otros" (configuraciones, otras webs…).

**La misma sesión sin enjaulado y con enjaulado.** En los dos casos, `web1` empieza en la **misma carpeta real**, `/home/web1`. Lo que cambia es cómo se llama esa carpeta y si puede salir de ella:

| En la sesión FTP | Sin chroot (`chroot_local_user=NO`) | Con chroot (`chroot_local_user=YES`) |
|---|---|---|
| `pwd` al entrar | `/home/web1` (ruta real) | `/` |
| `ls` | `index.html` | `index.html` (los mismos archivos) |
| `cd ..` | Sube a `/home` | Se queda en `/` (no hay nada por encima) |
| `cd /` y `ls` | La raíz real: `bin`, `etc`, `home`, `var`… | El contenido de `/home/web1` |
| `cd /home/web2` | `550`: lo impiden los permisos `750` | `550`: esa ruta no existe en la jaula |
| `get /etc/passwd` | **Lo descarga** (permisos `644`, legible por todos) | `550`: no existe |
| `get /etc/shadow` | `550`: lo impiden los permisos (solo root) | `550`: no existe |

Es el mismo archivo, visto con dos rutas distintas:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#6a9955">Ruta real en el servidor     Sin chroot, web1 ve        Con chroot, web1 ve</span>
/                            /                          <span style="color:#f48771">(no existe)</span>
├── etc/passwd               /etc/passwd                <span style="color:#f48771">(no existe)</span>
└── home/
    └── web1/                /home/web1                 <span style="color:#dcdcaa">/</span>
        └── index.html       /home/web1/index.html      <span style="color:#dcdcaa">/index.html</span></pre>

Sin enjaulado, el único límite son los **permisos** de Linux: el usuario llega por FTP a los mismos sitios que si entrara al servidor por SSH. Con enjaulado, `/home/web1` pasa a llamarse `/` y todo lo de fuera desaparece para esa sesión.

El enjaulado limita solo el **lado del servidor**. Desde su equipo, el usuario puede subir cualquier archivo propio, pero siempre quedará dentro de `/home/web1`. Tampoco puede descargar ni modificar nada de fuera de esa carpeta.

La carpeta personal no la define vsftpd. Es el 6.º campo del usuario en `/etc/passwd`, que escribió `useradd -m` (por defecto `/home/<usuario>`). Al iniciar sesión, vsftpd lee ese campo y convierte esa carpeta en la raíz de la sesión:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ getent passwd web1</span>
web1:x:1001:1002::<span style="color:#dcdcaa">/home/web1</span>:/bin/bash</pre>

Se puede cambiar con `sudo usermod -d /nueva/ruta -m web1`. Para usar otra carpeta solo en FTP también existe la opción `local_root=/ruta` en `vsftpd.conf`.

**¿Por qué hace falta `allow_writeable_chroot=YES`?** Desde la versión 2.3.5, vsftpd **se niega** a enjaular a un usuario en una carpeta en la que ese usuario puede escribir, y corta la conexión con este error:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#f48771">500 OOPS: vsftpd: refusing to run with writable root inside chroot()</span></pre>

El motivo es de seguridad: si el usuario puede escribir en la raíz de su jaula, puede crear dentro carpetas como `/etc` o `/lib` con ficheros falsos. Algunas funciones del sistema buscan esos ficheros en rutas fijas, y dentro de la jaula leerían los del usuario, lo que puede servir para escalar privilegios.

Nuestra carpeta personal tiene permisos `750` y su dueño es el propio usuario, así que **es escribible**. `allow_writeable_chroot=YES` desactiva esa comprobación y permite el acceso. Es lo más sencillo para la práctica, pero en producción se prefiere:

1. Dejar la raíz de la jaula **sin** permiso de escritura: `sudo chmod a-w /home/web1`.
2. Crear dentro una subcarpeta escribible para las subidas: `sudo mkdir /home/web1/subidas` y `sudo chown web1:web1 /home/web1/subidas`.

Así no hace falta `allow_writeable_chroot`.

> Existen excepciones: con `chroot_list_enable=YES`, los usuarios listados en `chroot_list_file` (por defecto `/etc/vsftpd.chroot_list`) **no** quedan enjaulados. Estas líneas aparecen comentadas en el fichero original.

#### Modos de conexión

| Opción | Qué hace |
|---|---|
| `connect_from_port_20=YES` | En **modo activo**, el servidor abre la conexión de datos desde su puerto 20, el puerto estándar de datos FTP |
| `pasv_enable=YES` | Permite el **modo pasivo** |
| `pasv_min_port=40000` y `pasv_max_port=40100` | Rango de puertos que el servidor ofrece en modo pasivo (101 puertos, uno por transferencia simultánea). **Debe coincidir con el que se abra en el cortafuegos** ([Parte 7](#parte-7-abrir-puertos-en-el-cortafuegos-con-ufw)). Si no se limita, vsftpd usa cualquier puerto alto y habría que abrirlos todos |

#### Registro y sistema

| Opción | Qué hace |
|---|---|
| `xferlog_enable=YES` | Registra subidas y descargas en `/var/log/vsftpd.log` |
| `dirmessage_enable=YES` | Si una carpeta contiene un fichero `.message`, muestra su texto al entrar en ella |
| `use_localtime=YES` | Muestra las fechas de los listados en hora local, no en UTC |
| `secure_chroot_dir=/var/run/vsftpd/empty` | Carpeta **vacía** y sin permiso de escritura donde vsftpd encierra sus propios procesos sin privilegios. Es seguridad interna del servidor, no de los usuarios |
| `pam_service_name=vsftpd` | Autentica a los usuarios con las reglas de `/etc/pam.d/vsftpd`. Esas reglas comprueban la contraseña, rechazan a los usuarios de `/etc/ftpusers` (como `root`) y exigen una shell válida, de ahí el `-s /bin/bash` de la Parte 4 |

### 4. Reiniciar el servicio

vsftpd solo lee la configuración al arrancar, así que hay que reiniciarlo para aplicar los cambios y comprobar que sigue activo. Si hubiera un error en el fichero, aquí aparecería `failed`.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ sudo systemctl restart vsftpd</span>
<span style="color:#89d185">$ systemctl status vsftpd --no-pager</span>
<span style="color:#4ec9b0">●</span> vsftpd.service - vsftpd FTP server
     Loaded: loaded (/usr/lib/systemd/system/vsftpd.service; <span style="color:#4ec9b0">enabled</span>; preset: enabled)
     Active: <span style="color:#4ec9b0">active (running)</span> since Tue 2026-11-03 18:54:42 CET; 28s ago
    Process: 3298 ExecStartPre=/bin/mkdir -p /var/run/vsftpd/empty (code=exited, status=0/SUCCESS)
   Main PID: 3299 (vsftpd)</pre>

La línea `ExecStartPre` muestra que, antes de arrancar, el servicio crea la carpeta vacía de `secure_chroot_dir`.

## Parte 6: Conectar desde la consola

### 1. Instalar un cliente FTP de consola

```bash
sudo apt install lftp
```

`lftp` es un cliente más completo (`lftp web1@192.168.56.101`). En las capturas se usa el cliente clásico `ftp`, que funciona igual para lo que hacemos aquí.

### 2. Averiguar la IP del servidor

Nos conectamos a la IP del **segundo adaptador** (`enp0s8`), la de la red solo-anfitrión, para que la prueba sea la misma que hará después el anfitrión:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ ip addr show</span>
…
3: enp0s8: &lt;BROADCAST,MULTICAST,UP,LOWER_UP&gt; mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:3b:dd:41 brd ff:ff:ff:ff:ff:ff
    inet <span style="color:#dcdcaa">192.168.56.101</span>/24 brd 192.168.56.255 scope global dynamic noprefixroute enp0s8
…</pre>

### 3. Primer intento: falta la lista de usuarios

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ ftp 192.168.56.101</span>
Connected to 192.168.56.101.
<span style="color:#f48771">500 OOPS: cannot read user list file:/etc/vsftpd.userlist</span>
ftp&gt; bye</pre>

En la configuración activamos `userlist_enable` con el fichero `/etc/vsftpd.userlist`, pero ese fichero no existe. Lo creamos con los dos usuarios autorizados y cerramos la sesión fallida con `bye`:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ printf 'web1\nweb2\n' | sudo tee /etc/vsftpd.userlist</span>
web1
web2</pre>

- `printf` genera el texto, con `\n` como salto de línea.
- `sudo tee` lo escribe en el fichero (y lo muestra en pantalla). Se usa `tee` porque `sudo printf … > /etc/vsftpd.userlist` **no** funciona: la redirección `>` la hace nuestra shell, sin permisos de administrador, antes de que entre en juego `sudo`.

### 4. Segundo intento: sesión iniciada y enjaulada

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ ftp 192.168.56.101</span>
Connected to 192.168.56.101.
<span style="color:#dcdcaa">220</span> (vsFTPd 3.0.5)
Name (192.168.56.101:user): web1
<span style="color:#dcdcaa">331</span> Please specify the password.
Password:
<span style="color:#dcdcaa">230</span> Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp&gt; pwd
Remote directory: <span style="color:#dcdcaa">/</span>
ftp&gt; cd /etc
<span style="color:#f48771">550 Failed to change directory.</span>
ftp&gt; bye
<span style="color:#dcdcaa">221</span> Goodbye.</pre>

- `pwd` devuelve `/`, aunque en realidad estamos en `/home/web1`: es el **enjaulado**.
- `cd /etc` falla, porque dentro de la jaula no existe ninguna carpeta `/etc`.

Cada respuesta del servidor empieza por un código. La primera cifra indica el tipo: **2** correcto, **3** falta algo más, **4** error temporal, **5** error definitivo.

| Código | Significado |
|---|---|
| `220` | Servicio listo (saludo al conectar) |
| `331` | Usuario aceptado, falta la contraseña |
| `230` | Sesión iniciada |
| `227` | Entrando en modo pasivo (incluye IP y puerto) |
| `221` | Cierre de sesión |
| `500` | Error; en vsftpd, `500 OOPS` es un error grave de configuración |
| `550` | Acción no realizada: no existe o no hay permiso |

## Parte 7: Abrir puertos en el cortafuegos con ufw

### 1. Instalar ufw y el servidor SSH

`ufw` (*Uncomplicated Firewall*) simplifica la gestión del cortafuegos de Linux. Instalamos también `openssh-server` para poder administrar el servidor por SSH:

```bash
sudo apt install ufw openssh-server
```

### 2. Añadir las reglas

| Puerto | Servicio |
|---|---|
| `22/tcp` | SSH, para administrar el servidor (y SFTP, que es transferencia de archivos **sobre SSH**, un protocolo distinto de FTP) |
| `21/tcp` | FTP, canal de control |
| `40000:40100/tcp` | FTP, canal de datos en modo pasivo (el rango de `pasv_min_port`-`pasv_max_port`) |
| `80/tcp` | HTTP, para el servidor web |

El puerto 20 (datos en modo activo) no hace falta abrirlo: en modo activo es el servidor quien abre la conexión **de salida**, y ufw permite por defecto todo el tráfico saliente.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ sudo ufw allow 22/tcp</span>
Reglas actualizadas
Reglas actualizadas (v6)
<span style="color:#89d185">$ sudo ufw allow 21/tcp</span>
Reglas actualizadas
Reglas actualizadas (v6)
<span style="color:#89d185">$ sudo ufw allow 40000-40100/tcp</span>
<span style="color:#f48771">ERROR: Puerto erróneo</span>
<span style="color:#89d185">$ sudo ufw allow 40000:40100/tcp</span>
Reglas actualizadas
Reglas actualizadas (v6)
<span style="color:#89d185">$ sudo ufw allow 80/tcp</span>
Reglas actualizadas
Reglas actualizadas (v6)</pre>

- En ufw, los rangos de puertos se escriben con **dos puntos** (`40000:40100`), no con guion. Además, un rango exige indicar el protocolo (`/tcp`).
- Cada regla se crea para IPv4 y para IPv6 (`v6`).

> El puerto 22 se abre **antes** de activar el cortafuegos. Si administráramos el servidor por SSH y activáramos ufw sin esa regla, perderíamos la conexión.

### 3. Activar el cortafuegos y ver las reglas

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ sudo ufw enable</span>
El cortafuegos está activo y habilitado en el arranque del sistema
<span style="color:#89d185">$ sudo ufw status numbered</span>
Estado: <span style="color:#4ec9b0">activo</span>

     Hasta                      Acción      Desde
     -----                      ------      -----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 21/tcp                     ALLOW IN    Anywhere
[ 3] 40000:40100/tcp            ALLOW IN    Anywhere
[ 4] 80/tcp                     ALLOW IN    Anywhere
[ 5] 22/tcp (v6)                ALLOW IN    Anywhere (v6)
[ 6] 21/tcp (v6)                ALLOW IN    Anywhere (v6)
[ 7] 40000:40100/tcp (v6)       ALLOW IN    Anywhere (v6)
[ 8] 80/tcp (v6)                ALLOW IN    Anywhere (v6)</pre>

`numbered` añade el número de cada regla, que sirve para borrarla: `sudo ufw delete 4`.

## Parte 8: Ver el diálogo FTP en modo depuración

Con `ftp -d` (*debug*), el cliente muestra los comandos que envía al servidor (líneas `--->`), además de las respuestas:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ ftp -d 192.168.56.101</span>
Connected to 192.168.56.101.
220 (vsFTPd 3.0.5)
Name (192.168.56.101:user): web1
<span style="color:#dcdcaa">---&gt; USER web1</span>
331 Please specify the password.
Password:
<span style="color:#dcdcaa">---&gt; PASS XXXX</span>
230 Login successful.
<span style="color:#dcdcaa">---&gt; SYST</span>
215 UNIX Type: L8
Remote system type is UNIX.
Using binary mode to transfer files.
<span style="color:#dcdcaa">---&gt; FEAT</span>
211-Features:
 EPRT
 EPSV
 MDTM
 PASV
 REST STREAM
 SIZE
 TVFS
211 End</pre>

| Comando | Para qué |
|---|---|
| `USER` / `PASS` | Enviar el usuario y la contraseña. El cliente oculta la contraseña como `XXXX` **en pantalla**, pero por la red viaja en claro |
| `SYST` | Preguntar el tipo de sistema del servidor (`UNIX`) |
| `FEAT` | Preguntar qué extensiones del protocolo admite el servidor |

Extensiones que anuncia vsftpd:

| Extensión | Significado |
|---|---|
| `PASV` / `EPSV` | Modo pasivo (`EPSV` es la versión extendida, válida también para IPv6) |
| `EPRT` | Modo activo extendido (sustituye a `PORT`, válido para IPv6) |
| `MDTM` | Consultar la fecha de modificación de un archivo |
| `SIZE` | Consultar el tamaño de un archivo |
| `REST STREAM` | Reanudar una transferencia interrumpida |
| `TVFS` | Rutas con formato Unix (`/carpeta/archivo`) |

### Activar y desactivar el modo pasivo

El comando `passive` del cliente activa o desactiva el modo pasivo. Si se escribe mal, el cliente no lo reconoce:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">ftp&gt; pasive off
<span style="color:#f48771">?Invalid command.</span>
ftp&gt; passive off
Passive mode: off; fallback to active mode: off.</pre>

Con el modo pasivo desactivado, el siguiente `ls` o `get` se haría en **modo activo**: el cliente enviaría `EPRT`/`PORT` con su puerto y el servidor abriría la conexión de datos desde el puerto 20. `passive on` vuelve al modo pasivo (`EPSV`/`PASV`).

## Parte 9: Cliente gráfico FileZilla

### 1. Crear el sitio en el Gestor de sitios

Desde el anfitrión abrimos FileZilla y vamos a **Archivo → Gestor de sitios → Nuevo sitio**. En la pestaña **General**:

| Campo | Valor |
|---|---|
| Protocolo | FTP - Protocolo de Transferencia de Archivos |
| Servidor / Puerto | `192.168.56.101` / `21` |
| Cifrado | **Usar sólo FTP plano (inseguro)**, porque nuestro servidor no tiene TLS configurado |
| Modo de acceso | Normal (pide usuario y contraseña) |
| Usuario / Contraseña | `web1` / `web1` |

![Pestaña General del Gestor de sitios de FileZilla](imagenes/filezilla-gestor-de-sitios.png)

En la pestaña **Opciones de Transferencia** se elige el modo: *Predeterminado* (el de la configuración general de FileZilla, normalmente pasivo), *Activo* o *Pasivo*. Así podemos probar los dos modos de la [Parte 1](#2-modo-activo-y-modo-pasivo).

![Opciones de transferencia del sitio: modo predeterminado, activo o pasivo](imagenes/filezilla-modo-transferencia.png)

### 2. Conectar

Al pulsar **Conectar**, FileZilla avisa de que el FTP plano es inseguro: el usuario, la contraseña y los archivos viajarán sin cifrar. En nuestra red local de prueba aceptamos el aviso.

![Aviso de conexión FTP insegura en FileZilla](imagenes/filezilla-aviso-ftp-inseguro.png)

### 3. Transferir archivos

El panel izquierdo es el equipo local y el derecho, el servidor. Para subir un archivo basta con arrastrarlo de un panel al otro (o hacer doble clic sobre él). El registro superior muestra el resultado: `Transferencia correcta`.

![Archivo subido al servidor con FileZilla](imagenes/filezilla-transferencia-correcta.png)

La captura confirma la configuración:

- **Sitio remoto `/`**: el usuario está enjaulado en `/home/web1`.
- **Permisos `-rw-r--r--`** (`644`) del archivo subido: es el resultado de `local_umask=022`.
- **Propietario `1001 1002`**: son el `uid` de `web1` y el `gid` de su grupo `web1` (los vimos con `id web1`). FileZilla muestra números porque el servidor no envía los nombres.

---

## Anexo: Permisos y `umask` en Linux

### 1. Los tres tipos de permiso

Cada archivo y carpeta tiene un **propietario** y un **grupo**, y tres juegos de permisos: para el propietario (`u`), para el grupo (`g`) y para el resto (`o`, *others*).

| Permiso | Letra | Valor | En un archivo | En una carpeta |
|---|---|---|---|---|
| Lectura | `r` | 4 | Ver el contenido | Listar lo que contiene (`ls`) |
| Escritura | `w` | 2 | Modificarlo | Crear, borrar o renombrar archivos dentro |
| Ejecución | `x` | 1 | Ejecutarlo como programa | **Entrar** en ella (`cd`) y acceder a lo que contiene |

Cada juego se escribe como la **suma** de sus valores, un dígito por juego:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#dcdcaa">d</span> <span style="color:#89d185">rwx</span> <span style="color:#569cd6">r-x</span> <span style="color:#f48771">---</span>     /home/web1
  <span style="color:#89d185">4+2+1</span> <span style="color:#569cd6">4+0+1</span> <span style="color:#f48771">0+0+0</span>
  <span style="color:#89d185"> = 7 </span> <span style="color:#569cd6"> = 5 </span> <span style="color:#f48771"> = 0 </span>    →  <span style="color:#dcdcaa">750</span>
  <span style="color:#89d185">dueño</span> <span style="color:#569cd6">grupo</span> <span style="color:#f48771">otros</span></pre>

La primera letra es el tipo: `d` carpeta, `-` archivo, `l` enlace simbólico.

| Octal | Letras | Uso típico |
|---|---|---|
| `755` | `rwxr-xr-x` | Carpetas y programas: todos entran o ejecutan, solo el dueño modifica |
| `750` | `rwxr-x---` | Carpetas privadas del dueño, accesibles para su grupo |
| `644` | `rw-r--r--` | Archivos normales (por ejemplo, páginas web): todos leen, solo el dueño modifica |
| `600` | `rw-------` | Archivos privados (claves, configuraciones con contraseñas) |

Se cambian con `chmod` (`chmod 750 carpeta` o `chmod g+w archivo`), y el propietario y el grupo con `chown usuario:grupo archivo`.

### 2. `umask`: los permisos por defecto

Cuando un programa crea un archivo, pide unos permisos **base**:

- Archivos: `666` (`rw-rw-rw-`). Nunca se da ejecución por defecto.
- Carpetas: `777` (`rwxrwxrwx`).

La **`umask`** (*máscara de usuario*) indica qué permisos **se quitan** a esa base. Cada bit que vale 1 en la máscara se elimina del resultado:

| `umask` | Archivo (base 666) | Carpeta (base 777) | Quién puede leer |
|---|---|---|---|
| `022` | `644` `rw-r--r--` | `755` `rwxr-xr-x` | Todos; solo el dueño escribe |
| `002` | `664` `rw-rw-r--` | `775` `rwxrwxr-x` | Todos; dueño **y grupo** escriben |
| `027` | `640` `rw-r-----` | `750` `rwxr-x---` | Dueño y grupo; los demás, nada |
| `077` | `600` `rw-------` | `700` `rwx------` | Solo el dueño |

> No es una resta, sino "quitar bits": un permiso que no estaba no se puede quitar. Con `umask 033`, un archivo queda en `644` (no en `633`): la máscara quita `w` y `x` al grupo y a otros, pero la `x` no estaba en la base `666`.

En la terminal:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ umask</span>
0002
<span style="color:#89d185">$ umask -S</span>
u=rwx,g=rwx,o=rx
<span style="color:#89d185">$ umask 027</span>          <span style="color:#6a9955"># solo para esta terminal</span>
<span style="color:#89d185">$ touch prueba.txt &amp;&amp; ls -l prueba.txt</span>
-rw-r----- 1 user user 0 nov  3 19:10 prueba.txt</pre>

- `umask` sin argumentos muestra la máscara actual. El primer `0` corresponde a permisos especiales y se puede ignorar. En Ubuntu y Mint, los usuarios normales suelen tener `0002` y `root`, `0022`.
- `umask -S` muestra los permisos que **sí** se conceden, en letras.
- `umask 027` cambia la máscara solo en la terminal actual. Para hacerlo permanente se añade a `~/.bashrc`.

### 3. `umask` en vsftpd

vsftpd **no** usa la `umask` de la terminal, sino la de su configuración:

| Opción | Se aplica a | Por defecto |
|---|---|---|
| `local_umask` | Lo que suben los usuarios locales (`web1`, `web2`) | `077` → archivos `600` |
| `anon_umask` | Lo que suben los usuarios anónimos | `077` |
| `file_open_mode` | Base para los archivos subidos | `0666` |

Con el valor por defecto (`077`), una página subida por `web1` quedaría en `600` y el servidor web (que funciona con otro usuario, `www-data`) no podría leerla. Con `local_umask=022` queda en `644`, legible por todos pero modificable solo por su dueño. Es lo que vimos en FileZilla.

---

## Anexo: Servicios en Linux con systemd

### 1. Qué es un servicio

Un **servicio** (o *demonio*, *daemon*) es un programa que funciona en segundo plano, sin ventana, esperando peticiones: `vsftpd` (FTP), `ssh` (acceso remoto), `apache2` o `nginx` (web), `docker`… Muchos terminan en `d` por *daemon*.

En Ubuntu, Mint y casi todas las distribuciones actuales, los servicios los gestiona **systemd**: el primer proceso que arranca el sistema (PID 1), que inicia los servicios, los vigila y los detiene al apagar. Cada servicio se describe en un fichero de **unidad** (`vsftpd.service`), y se controla con la orden **`systemctl`**.

### 2. Dos estados independientes: ahora y al arrancar

Un servicio tiene **dos** estados que no dependen el uno del otro:

| | Pregunta | Valores | Se cambia con |
|---|---|---|---|
| **Estado actual** | ¿Está funcionando **ahora**? | `active (running)` / `inactive (dead)` / `failed` | `start`, `stop`, `restart` |
| **Arranque automático** | ¿Se iniciará **al encender** el equipo? | `enabled` / `disabled` / `masked` | `enable`, `disable`, `mask` |

Por eso es posible tener un servicio funcionando que no volverá a arrancar tras reiniciar (`active` + `disabled`), o uno configurado para arrancar que ahora está parado (`inactive` + `enabled`). `systemctl status` muestra los dos:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">     Loaded: loaded (/usr/lib/systemd/system/vsftpd.service; <span style="color:#dcdcaa">enabled</span>; preset: enabled)   <span style="color:#6a9955">← al arrancar</span>
     Active: <span style="color:#dcdcaa">active (running)</span> since Tue 2026-11-03 18:45:41 CET            <span style="color:#6a9955">← ahora</span></pre>

`preset: enabled` indica el valor por defecto que propone la distribución. En Debian, Ubuntu y Mint, al instalar un servicio con `apt` normalmente queda **ya habilitado y arrancado**. Aun así, conviene ejecutar `enable --now` para asegurarse.

### 3. Órdenes básicas

Las órdenes que **cambian** algo necesitan `sudo`. Las que solo **consultan** (`status`, `is-active`, `list-units`…) no.

| Orden | Qué hace |
|---|---|
| `sudo systemctl start vsftpd` | Arranca el servicio ahora |
| `sudo systemctl stop vsftpd` | Lo detiene ahora |
| `sudo systemctl restart vsftpd` | Lo detiene y lo vuelve a arrancar (corta las conexiones abiertas) |
| `sudo systemctl reload vsftpd` | Le pide que vuelva a leer su configuración **sin** detenerse. Solo funciona si el servicio lo admite |
| `sudo systemctl reload-or-restart vsftpd` | Recarga si se puede y, si no, reinicia |
| `systemctl status vsftpd` | Muestra el estado, el proceso y las últimas líneas del registro |
| `sudo systemctl enable vsftpd` | Lo habilita para que arranque al encender el equipo |
| `sudo systemctl disable vsftpd` | Quita el arranque automático (no lo detiene ahora) |
| `sudo systemctl enable --now vsftpd` | Habilita **y** arranca ahora |
| `sudo systemctl disable --now vsftpd` | Deshabilita **y** detiene ahora |
| `systemctl is-active vsftpd` | Responde solo `active` o `inactive` (útil en scripts) |
| `systemctl is-enabled vsftpd` | Responde solo `enabled` o `disabled` |

> El nombre completo de la unidad es `vsftpd.service`, pero `systemctl` añade `.service` si no se escribe.

### 4. Qué hace realmente `enable`

Al arrancar, systemd va alcanzando **objetivos** (*targets*). El habitual en un servidor es `multi-user.target`: sistema completo con red, sin entorno gráfico. Cada objetivo tiene una carpeta `…target.wants/` con enlaces a los servicios que debe arrancar.

`enable` **crea un enlace simbólico** en esa carpeta, y `disable` lo **borra**:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ sudo systemctl disable vsftpd</span>
Removed "/etc/systemd/system/multi-user.target.wants/vsftpd.service".
<span style="color:#89d185">$ sudo systemctl enable vsftpd</span>
Created symlink /etc/systemd/system/multi-user.target.wants/vsftpd.service → /usr/lib/systemd/system/vsftpd.service.</pre>

En la Parte 3 no apareció la línea `Created symlink` porque el servicio **ya** estaba habilitado desde la instalación. Las líneas `Synchronizing state … with SysV service script` aparecen porque vsftpd también trae un script de arranque del sistema antiguo (SysV, en `/etc/init.d/`), y systemd mantiene los dos sincronizados.

### 5. Quitar el arranque automático: `disable` frente a `mask`

| | `disable` | `mask` |
|---|---|---|
| ¿Arranca al encender? | No | No |
| ¿Se puede arrancar a mano con `start`? | Sí | **No**: responde `Unit vsftpd.service is masked` |
| ¿Puede arrancarlo otro servicio que dependa de él? | Sí | No |
| Cómo funciona | Borra el enlace de `…target.wants/` | Enlaza la unidad a `/dev/null` |
| Cómo se deshace | `enable` | `unmask` |

- **`disable`** es lo normal cuando un servicio no tiene que arrancar solo, pero queremos poder usarlo a mano.
- **`mask`** se usa para **bloquear** por completo un servicio que no debe funcionar nunca, por ejemplo uno que choca con otro por el mismo puerto (dos servidores web en el 80).

Para dejar de usar el servidor FTP:

```bash
sudo systemctl disable --now vsftpd   # lo para y no volverá a arrancar
sudo systemctl mask vsftpd            # opcional: impide arrancarlo de cualquier forma
sudo systemctl unmask vsftpd          # deshace el mask
```

### 6. Listar servicios

| Orden | Qué muestra |
|---|---|
| `systemctl list-units --type=service` | Servicios **cargados** ahora y su estado |
| `systemctl list-units --type=service --state=running` | Solo los que están en marcha |
| `systemctl list-unit-files --type=service` | **Todos** los servicios instalados y si están `enabled`, `disabled`, `masked` o `static` |
| `systemctl --failed` | Los que han fallado |

`static` significa que el servicio no se puede habilitar por sí solo: lo arranca otro servicio cuando lo necesita.

### 7. Ver los registros con `journalctl`

systemd guarda la salida de todos los servicios en un **diario** (*journal*). Cuando un `restart` falla, aquí está el motivo:

| Orden | Qué muestra |
|---|---|
| `journalctl -u vsftpd` | Todo el registro de la unidad `vsftpd` |
| `journalctl -u vsftpd -n 20` | Las 20 últimas líneas |
| `journalctl -u vsftpd -f` | Las líneas nuevas en directo (`Ctrl+C` para salir) |
| `journalctl -u vsftpd -b` | Solo desde el último arranque del equipo |
| `journalctl -u vsftpd --since "10 min ago"` | Solo los últimos 10 minutos |
| `journalctl -xeu vsftpd` | El final del registro, con explicaciones (`-x`). Es lo que sugiere systemd cuando un servicio falla |

> vsftpd también escribe **sus propias** transferencias en `/var/log/vsftpd.log` (por `xferlog_enable=YES`). El diario de systemd recoge los arranques, paradas y errores del servicio.

### 8. Ficheros de unidad

`systemctl cat vsftpd` muestra el fichero que describe el servicio. Es similar a este:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap"><span style="color:#89d185">$ systemctl cat vsftpd</span>
<span style="color:#6a9955"># /usr/lib/systemd/system/vsftpd.service</span>
<span style="color:#569cd6">[Unit]</span>
Description=<span style="color:#ce9178">vsftpd FTP server</span>
After=<span style="color:#ce9178">network.target</span>

<span style="color:#569cd6">[Service]</span>
Type=<span style="color:#ce9178">simple</span>
ExecStart=<span style="color:#ce9178">/usr/sbin/vsftpd /etc/vsftpd.conf</span>
ExecReload=<span style="color:#ce9178">/bin/kill -HUP $MAINPID</span>
ExecStartPre=<span style="color:#ce9178">-/bin/mkdir -p /var/run/vsftpd/empty</span>

<span style="color:#569cd6">[Install]</span>
WantedBy=<span style="color:#ce9178">multi-user.target</span></pre>

| Sección / línea | Qué indica |
|---|---|
| `[Unit]` `Description` | El nombre que aparece en `status` |
| `After=network.target` | Arrancar **después** de la red (un servidor FTP sin red no sirve) |
| `[Service]` `ExecStart` | La orden que lanza el servicio, con su fichero de configuración |
| `ExecStartPre` | Una orden previa: crear la carpeta vacía de `secure_chroot_dir` (la vimos en el `status` de la Parte 5) |
| `ExecReload` | Qué hace `reload`: enviar la señal `HUP`, que vsftpd interpreta como "vuelve a leer la configuración" |
| `[Install]` `WantedBy=multi-user.target` | En qué objetivo crea `enable` el enlace. Sin esta sección, el servicio sería `static` |

Los ficheros de unidad están en dos sitios:

| Carpeta | Quién la usa |
|---|---|
| `/usr/lib/systemd/system/` | Los paquetes instalados. **No se edita**: una actualización lo sobrescribiría |
| `/etc/systemd/system/` | El administrador. Tiene **prioridad** sobre la anterior. Aquí están los enlaces de `enable` |

Para cambiar algo de un servicio (por ejemplo, que se reinicie solo si se cae), se usa `sudo systemctl edit vsftpd`. Abre un fichero vacío en `/etc/systemd/system/vsftpd.service.d/override.conf` donde se escriben **solo** las líneas que cambian:

```ini
[Service]
Restart=on-failure
```

Si se edita a mano algún fichero de unidad, hay que avisar a systemd con `sudo systemctl daemon-reload` antes de reiniciar el servicio. `systemctl edit` lo hace automáticamente.
