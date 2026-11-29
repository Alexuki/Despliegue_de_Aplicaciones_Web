# Práctica 1 — Servidor de transferencia de ficheros

| **Alumno** | Alejandro Martínez Corral |
|---|---|
| **Módulo** | Despliegue de Aplicaciones Web |
| **Unidad** | UD2 Despliegue en el entorno de desarrollo |
| **Entorno** | Servidor: VM Ubuntu 24.04 `server-ftp` (Multipass), IP `10.97.0.61` · Cliente: Ubuntu 26.04 (equipo anfitrión) |

---

## Entorno de trabajo

El servidor es una máquina virtual Ubuntu 24.04 creada con Multipass (2 CPU, 2 GiB de RAM, 10 GiB de disco), y el equipo anfitrión hace de cliente. Así cliente y servidor son máquinas distintas, como en un caso real, y el cortafuegos y las cuotas se configuran en el servidor sin tocar el equipo de trabajo. El servidor no tiene escritorio: se administra por terminal, y las herramientas gráficas (FileZilla, navegador) se usan desde el cliente.

![Entorno: la VM server-ftp en marcha con la IP 10.97.0.61](imagenes/00_02.png)

### Datos de la práctica

| Dato | Valor |
|---|---|
| Servidor | VM `server-ftp`, IP `10.97.0.61`, vsftpd 3.0.5 |
| Cliente | Equipo anfitrión, IP `10.97.0.1` en la red de Multipass |
| Puertos abiertos en el servidor | 22 (SSH/SFTP), 21 (control FTP), 40000-40100 (datos en modo pasivo) |

Usuarios del servidor:

| Usuario | Contraseña | Para qué |
|---|---|---|
| `web1` | `web1` | Usuario FTP (grupo `webdev`) |
| `web2` | `web2` | Usuario FTP (grupo `webdev`) |
| `web3` | `web3` | Usuario FTP (grupo `webdev`), dado de alta en el paso 9 |
| `ubuntu` | *(ninguna: cuenta bloqueada)* | Administración de la VM. Lo crea Multipass, tiene `sudo` y se entra con `multipass shell`, que usa una clave SSH. No puede entrar por FTP |

Las contraseñas de `web1` y `web2` son solo de laboratorio, porque en el paso 6 se verán en texto plano.

Rutas que ve cada usuario y su equivalente real en el servidor:

| Lo que ve `web1` | Ruta real en el servidor | Por qué |
|---|---|---|
| Por **FTP**: `/` | `/home/web1` | Enjaulado de vsftpd (`chroot_local_user=YES`): su carpeta personal pasa a ser su raíz |
| Por **FTP**: `/prueba_ftp.txt` | `/home/web1/prueba_ftp.txt` | |
| Por **FTP**: `/etc` | (no existe para él: `550`) | Fuera de la jaula |
| Por **SFTP**: `/home/web1` | `/home/web1` | SFTP lo sirve SSH, que no tiene enjaulado configurado: ve las rutas reales |
| Por **SFTP**: `/var/www/html` | `/var/www/html` | Carpeta que publica Apache |

Lo mismo para `web2` con `/home/web2`. En cambio, el `/` de los comandos de cuotas (paso 8) es siempre el **disco del servidor**, no la carpeta de ningún usuario.

---

## Paso 1. Instalación de vsftpd

> Instalar `vsftpd`, comprobar que el servicio está activo y que escucha en el puerto 21.

### Respuesta

Desde el equipo cliente se abre una terminal en el servidor con `multipass shell server-ftp`. El prompt pasa a ser `ubuntu@server-ftp`, lo que indica que los comandos se ejecutan en el servidor.

![Paso 1.1: acceso a la terminal del servidor](imagenes/01_01.png)

Tras actualizar la lista de paquetes (`sudo apt update`), `sudo apt install vsftpd` instala el servidor FTP (versión 3.0.5) y su dependencia `ssl-cert`, que genera un certificado de prueba para poder usar FTPS. La línea `Created symlink … multi-user.target.wants/vsftpd.service` indica que el servicio queda habilitado para arrancar al encender el servidor.

![Paso 1.2: instalación de vsftpd](imagenes/01_03.png)

Comprobaciones:

- `systemctl status vsftpd`: el servicio está `enabled` (arranca con el sistema) y `active (running)`. El proceso principal es `/usr/sbin/vsftpd /etc/vsftpd.conf`, es decir, vsftpd leyendo su fichero de configuración.
- `sudo ss -lntp`: lista los puertos TCP en escucha con el proceso que los usa. La línea `LISTEN … *:21 … users:(("vsftpd",…))` confirma que vsftpd escucha en el puerto 21 en todas las direcciones del servidor (`*`).

![Paso 1.3: vsftpd activo y escuchando en el puerto 21](imagenes/01_04.png)

---

## Paso 2. Usuarios, grupo y permisos

> Crear dos usuarios de sistema, `web1` y `web2`, con su directorio propio, y un grupo común. Documentar los permisos asignados.

### Respuesta

Se crea el grupo común `webdev` y los dos usuarios:

- `sudo groupadd webdev`: crea el grupo de los desarrolladores web. Se usará en el paso 7 para que ambos puedan escribir en la carpeta publicada por el servidor web.
- `sudo useradd -m -s /bin/bash -G webdev web1` (y `web2`):
  - `-m` crea la carpeta personal (`/home/web1`), que será la carpeta del usuario por FTP;
  - `-s /bin/bash` le asigna un intérprete de comandos válido, porque vsftpd rechaza a los usuarios cuyo intérprete no está en `/etc/shells`;
  - `-G webdev` lo añade al grupo `webdev` como grupo secundario.
- `sudo passwd web1` (y `web2`): asigna la contraseña. Mientras se escribe, la terminal no muestra nada. Son contraseñas de laboratorio, porque en el paso 6 se verán en texto plano.

![Paso 2.1: creación del grupo webdev, de los usuarios web1 y web2 y de sus contraseñas](imagenes/02_01.png)

Comprobación de usuarios, grupo y permisos:

- `id web1`: `uid=1001(web1)` es el identificador del usuario; `gid=1002(web1)`, su grupo principal, que tiene su mismo nombre y Ubuntu crea automáticamente; y `groups=…,1001(webdev)` muestra que también pertenece al grupo común.
- `getent group webdev`: `webdev:x:1001:web1,web2` indica el nombre del grupo, su identificador (1001) y sus miembros.
- `ls -ld /home/web1 /home/web2`: `drwxr-x---` equivale a permisos **750**. El propietario (`web1`) tiene control total (`rwx`); su grupo principal puede leer y entrar (`r-x`); el resto de usuarios no tiene ningún permiso (`---`). Así `web1` no puede ver los archivos de `web2`, y viceversa.

No ha hecho falta cambiar los permisos: en Ubuntu 24.04, las carpetas personales nuevas se crean con `750` (`HOME_MODE 0750` en `/etc/login.defs`).

![Paso 2.2: usuarios, grupo y permisos 750 de las carpetas personales](imagenes/02_02.png)

---

## Paso 3. Configuración de vsftpd

> Configurar `/etc/vsftpd.conf`: desactivar el acceso anónimo, permitir la escritura a los usuarios locales, enjaularlos en su directorio y activar el modo pasivo con un rango de puertos.

### Respuesta

Antes de modificar la configuración se guarda una copia, `/etc/vsftpd.conf.original`, para poder recuperarla si algo falla. Se copia en lugar de renombrar porque vsftpd necesita `/etc/vsftpd.conf` para arrancar.

Con `grep -vE '^\s*(#|$)'` se muestran solo las opciones activas del fichero, sin comentarios ni líneas vacías. La configuración de partida de Ubuntu ya tiene desactivado el acceso anónimo (`anonymous_enable=NO`) y permite entrar a los usuarios locales (`local_enable=YES`), pero no permite escribir, no enjaula a los usuarios y no fija un rango de puertos para el modo pasivo.

![Paso 3.1: copia de seguridad y opciones activas de la configuración original](imagenes/03_01.png)

Con `sudo nano /etc/vsftpd.conf` se añade al final del fichero este bloque:

```ini
# ===== Práctica 1 =====
# Quién entra: solo los usuarios de la lista blanca
userlist_enable=YES
userlist_file=/etc/vsftpd.userlist
userlist_deny=NO
# Qué puede hacer: escribir; lo que se sube queda con permisos 644 (ficheros) y 755 (carpetas)
write_enable=YES
local_umask=022
# Enjaulado en su carpeta personal
chroot_local_user=YES
allow_writeable_chroot=YES
# Modo pasivo con un rango fijo de puertos
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
```

| Opción | Qué hace |
|---|---|
| `userlist_enable`, `userlist_file`, `userlist_deny=NO` | Activan una **lista blanca**: solo pueden entrar por FTP los usuarios de `/etc/vsftpd.userlist` (`web1` y `web2`), aunque el servidor tenga más usuarios |
| `write_enable=YES` | Permite escribir: subir, borrar, crear carpetas y renombrar. Sin ella el FTP es de solo lectura |
| `local_umask=022` | Lo que se sube queda con permisos `644` (ficheros) y `755` (carpetas), legibles por el servidor web |
| `chroot_local_user=YES` | **Enjaula** a cada usuario en su carpeta personal: esa carpeta pasa a ser su `/` y no puede salir de ella |
| `allow_writeable_chroot=YES` | Permite el enjaulado aunque el usuario pueda escribir en su carpeta. Sin ella, vsftpd rechaza la conexión por seguridad |
| `pasv_enable`, `pasv_min_port`, `pasv_max_port` | Activan el modo pasivo y fijan el rango de puertos de datos (40000-40100), que habrá que abrir en el cortafuegos |

Las opciones `anonymous_enable=NO` (sin acceso anónimo) y `local_enable=YES` (acceso de los usuarios del sistema) no se añaden porque ya están activas en la configuración por defecto de Ubuntu.

Después:

- `printf 'web1\nweb2\n' | sudo tee /etc/vsftpd.userlist`: crea la lista blanca, un usuario por línea. Se usa `sudo tee` porque con `sudo printf … > fichero` la redirección la haría el usuario normal, sin permiso en `/etc`.
- `sudo systemctl restart vsftpd`: vsftpd solo lee la configuración al arrancar, así que se reinicia para aplicar los cambios.
- `systemctl status vsftpd --no-pager`: el servicio vuelve a estar `active (running)`, así que la configuración no tiene errores (`--no-pager` escribe la salida en la terminal en lugar de abrirla en un visor).

![Paso 3.2: lista blanca de usuarios y reinicio del servicio con la nueva configuración](imagenes/03_02.png)

---

## Paso 4. Cortafuegos y modos activo y pasivo

> Abrir en el cortafuegos el puerto 21 y el rango pasivo, y comprobar la conexión en modo activo y en modo pasivo, documentando la diferencia.

### Respuesta

En el servidor se configura el cortafuegos `ufw`, que estaba inactivo:

- `sudo ufw allow 22/tcp`: SSH. Se abre **antes** de activar el cortafuegos, porque es el acceso de administración al servidor (`multipass shell` entra por SSH); sin esta regla se perdería la conexión. También lo usará SFTP en el paso 7.
- `sudo ufw allow 21/tcp`: el canal de **control** de FTP.
- `sudo ufw allow 40000:40100/tcp`: el canal de **datos** en modo pasivo, el rango fijado en `pasv_min_port`/`pasv_max_port`. En `ufw` los rangos se escriben con dos puntos e indicando el protocolo.
- `sudo ufw enable`: activa el cortafuegos y lo deja habilitado al arrancar el sistema. Avisa de que puede cortar las conexiones SSH; se acepta porque el 22 ya está permitido.
- `sudo ufw status numbered`: lista las reglas numeradas. Cada regla se crea para IPv4 y para IPv6 (`v6`).

El puerto 20, que usa el modo activo, no se abre: en ese modo es el servidor quien inicia la conexión de datos hacia el cliente, y `ufw` permite por defecto todo el tráfico saliente.

![Paso 4.1: reglas del cortafuegos del servidor para SSH, FTP y el rango pasivo](imagenes/04_01.png)

**Modo pasivo.** Desde el cliente se conecta con `ftp -d 10.97.0.61`. La opción `-d` (*debug*) muestra los comandos que el cliente envía al servidor (líneas `--->`) además de las respuestas del servidor, que empiezan por un código de tres cifras:

| Comando del cliente | Respuesta del servidor | Significado |
|---|---|---|
| (conexión al puerto 21) | `220 (vsFTPd 3.0.5)` | Servicio listo; saludo inicial |
| `USER web1` | `331 Please specify the password.` | Usuario aceptado (está en la lista blanca); falta la contraseña |
| `PASS XXXX` | `230 Login successful.` | Sesión iniciada. El cliente oculta la contraseña en pantalla, pero por la red viaja en claro (paso 6) |
| `SYST` | `215 UNIX Type: L8` | Tipo de sistema del servidor. El cliente pasa a modo binario, que transfiere los ficheros sin modificarlos |
| `FEAT` | `211-Features: EPRT EPSV MDTM PASV …` | Extensiones que admite el servidor, entre ellas `PASV`/`EPSV` (modo pasivo) y `EPRT` (modo activo) |

![Paso 4.2: conexión e inicio de sesión de web1 con el diálogo FTP visible](imagenes/04_02.png)

- `pwd` → `257 "/" is the current directory`: el usuario ve `/` aunque está en `/home/web1`. Es el **enjaulado** del paso 3.
- `ls`: antes de enviar el listado, el cliente pide el modo pasivo con `EPSV`, y el servidor responde `229 Entering Extended Passive Mode (|||40077|)`, es decir, que espera la conexión de datos en su puerto **40077**, dentro del rango 40000-40100 abierto en el cortafuegos. El **cliente** abre esa conexión; después, `LIST` pide el listado, `150` indica que empieza el envío y `226 Directory send OK` que ha terminado. La carpeta está vacía, por eso no aparece ningún fichero.

`EPSV` (*Extended Passive Mode*) es la versión moderna de `PASV`: en lugar de la IP y el puerto codificados (`227 … (10,97,0,61,156,109)`, solo IPv4), responde **solo el puerto** y el cliente usa la misma IP del canal de control, lo que funciona también con IPv6 y con NAT.

![Paso 4.3: enjaulado (pwd) y listado en modo pasivo (EPSV, puerto 40077)](imagenes/04_03.png)

**Modo activo.** En la misma sesión, `passive off` desactiva el modo pasivo y el cliente pasa a modo activo. Al hacer `ls`, el cliente envía `EPRT |1|10.97.0.1|33653|`: `EPRT` (*Extended Port*) es la versión moderna de `PORT` y le dice al servidor «conéctate tú a mí», indicando el protocolo (`1` = IPv4), **la IP del cliente** (`10.97.0.1`) y **un puerto del cliente** (33653) en el que este queda esperando. El servidor acepta con `200 EPRT command successful. Consider using EPSV.`, sugiriendo de paso el modo pasivo, y **el servidor** abre la conexión de datos hacia el cliente, desde su puerto 20 (`connect_from_port_20=YES`). Después llegan el listado (`150`) y la confirmación (`226`).

![Paso 4.4: listado en modo activo (EPRT con la IP y el puerto del cliente)](imagenes/04_04.png)

**Cortafuegos del cliente.** El modo activo funciona porque el cliente, el equipo anfitrión, tenía el cortafuegos desactivado (`ufw` inactivo, que es lo predeterminado en Ubuntu de escritorio), así que nada impedía que el servidor se conectara a él. Para ver la diferencia entre modos en condiciones realistas, se activa el cortafuegos del cliente con su política por defecto: **denegar todo lo entrante**, permitir lo saliente y denegar el tráfico reenviado. Antes se añaden las reglas mínimas para que la VM siga funcionando a través de la red de Multipass (`mpqemubrzone1`):

- `allow in … port 53` y `port 67 proto udp`: la VM usa el anfitrión como servidor DNS y DHCP.
- `route allow in/out on mpqemubrzone1`: permite el tráfico que el anfitrión reenvía entre la VM e Internet.

Ninguna de estas reglas permite que el servidor abra conexiones hacia puertos cualquiera del cliente, que es lo que necesita el modo activo.

![Paso 4.5: cortafuegos del cliente activado con las reglas mínimas para la red de la VM](imagenes/04_05.png)

Con el cortafuegos del cliente activo se repite la prueba. En **modo activo** el servidor acepta el `EPRT`, pero al intentar abrir la conexión de datos hacia el puerto del cliente (55791), el cortafuegos del cliente la descarta. El servidor lo reintenta durante un minuto (`connect_timeout`, 60 s) y responde **`425 Failed to establish connection`**: la sesión sigue abierta, pero no hay transferencia.

![Paso 4.6: el modo activo falla con el cortafuegos del cliente activo (425)](imagenes/04_06.png)

En la misma sesión, con `passive on`, el listado vuelve a funcionar al momento: en **modo pasivo** es el cliente quien abre la conexión hacia el puerto 40056 del servidor, y el cortafuegos del cliente permite las conexiones salientes y sus respuestas. `bye` envía `QUIT` y el servidor cierra la sesión con `221 Goodbye`.

![Paso 4.7: el modo pasivo funciona con el mismo cortafuegos; cierre de la sesión](imagenes/04_07.png)

**Diferencia entre los dos modos:**

| | Modo pasivo (`EPSV`/`PASV`) | Modo activo (`EPRT`/`PORT`) |
|---|---|---|
| Quién abre la conexión de datos | El **cliente**, hacia el servidor | El **servidor**, hacia el cliente |
| Puertos de datos | Uno del servidor, del rango 40000-40100 | Uno del cliente (aleatorio), desde el puerto 20 del servidor |
| Qué hay que abrir | El rango pasivo en el cortafuegos del **servidor** | Conexiones entrantes en el cortafuegos del **cliente** |
| Con el cliente protegido por un cortafuegos o detrás de NAT | Funciona | Falla (`425`) |

Por eso el modo pasivo es el que usan por defecto los clientes actuales, y el servidor tiene que abrir un rango de puertos en su cortafuegos.

---

## Paso 5. Cliente de consola y cliente gráfico

> Repetir la conexión con un cliente de línea de comandos (`ftp` o `lftp`) y con uno gráfico (FileZilla o WinSCP).

### Respuesta

**Cliente de línea de comandos.** Además del cliente `ftp` usado en el paso 4, se instala en el cliente `lftp` (`sudo apt install lftp`), más completo: admite FTP, FTPS y SFTP y reanuda transferencias. Con él se comprueban la lista blanca y el enjaulado:

- `lftp -u ubuntu 10.97.0.61`: el usuario `ubuntu` existe en el servidor, pero no está en `/etc/vsftpd.userlist`, así que vsftpd lo rechaza con `530 Permission denied`. La **lista blanca** funciona.
- `lftp -u web1 10.97.0.61`: inicia sesión `web1`. `lftp` no se conecta hasta el primer comando que lo necesita; por eso al principio el prompt muestra `~` y `pwd` solo muestra la dirección de la sesión.
- `cd /etc` → `550 Failed to change directory`: es el **enjaulado** (`chroot_local_user=YES`). La carpeta personal `/home/web1` es la raíz (`/`) de la sesión FTP de `web1`, que no puede salir de ella. Dentro de la jaula no existe ningún `/etc`, así que el usuario no puede recorrer el resto del sistema de ficheros del servidor. `cd` sin argumentos vuelve a la carpeta inicial, que es `/`.

![Paso 5.1: usuario fuera de la lista blanca rechazado (530) y web1 enjaulado (550 al intentar salir)](imagenes/05_02.png)

- `put ~/prueba_ftp.txt`: sube un fichero de prueba, lo que confirma que la escritura está permitida (`write_enable=YES`).
- `ls`: el fichero aparece con permisos `-rw-r--r--` (644), efecto de `local_umask=022`. El propietario aparece como número (`1001 1002`, el uid y el gid de `web1`) porque vsftpd, por defecto, muestra los identificadores numéricos en los listados (`text_userdb_names=NO`).

![Paso 5.2: subida de un fichero con put y permisos 644](imagenes/05_03.png)

**Cliente gráfico.** En el cliente se instala FileZilla (`sudo apt install filezilla`) y se crea un sitio en el **Gestor de sitios** con el segundo usuario, `web2`:

- Protocolo **FTP**, servidor `10.97.0.61`, puerto `21`.
- Cifrado: **Usar sólo FTP plano (inseguro)**, porque el servidor no tiene TLS activado (`ssl_enable=NO`).
- Modo de acceso **Normal**, con usuario y contraseña.
- En *Opciones de Transferencia*, modo **Pasivo**, el que funciona con el cortafuegos del cliente activo (paso 4).

![Paso 5.3: sitio server-ftp en el Gestor de sitios de FileZilla](imagenes/05_04.png)

Al conectar, FileZilla avisa de que con FTP plano la contraseña y los ficheros viajan sin cifrar; se acepta para la prueba en la red local (el riesgo se demuestra en el paso 6).

Tras iniciar sesión, el panel izquierdo muestra el equipo local y el derecho el servidor, donde la ruta remota es `/`: `web2` también está enjaulado en su carpeta. Se sube `prueba_ftp.txt` arrastrándolo de un panel a otro. El registro superior confirma la transferencia (*Transferencia correcta, transferidos 25 B*) y el fichero aparece en el servidor con permisos `-rw-r--r--` y propietario `1002 1003`, el uid y el gid de `web2`.

![Paso 5.4: web2 conectado con FileZilla y fichero subido al servidor](imagenes/05_07.png)

---

## Paso 6. Captura de tráfico: FTP frente a SFTP

> Capturar tráfico con `tcpdump` o Wireshark durante una conexión FTP y localizar la contraseña en texto plano. Repetir con SFTP y comprobar que ya no se ve.

### Respuesta

**Preparación de SFTP.** SFTP funciona sobre SSH, así que no hace falta instalar nada más: el servidor SSH ya está en la VM. Pero la imagen de Ubuntu que usa Multipass solo permite entrar por SSH con **clave**, no con contraseña (`PasswordAuthentication no` en `/etc/ssh/sshd_config.d/60-cloudimg-settings.conf`). Es lo que usa `multipass shell`. Como `web1` solo tiene contraseña, se activa el acceso con contraseña:

- `sed -i 's/…no/…yes/'`: cambia `no` por `yes` directamente en el fichero, sin abrir un editor (`-i` edita el fichero en el sitio).
- `sshd -t`: comprueba que la configuración de SSH no tiene errores; si no muestra nada, es correcta.
- `systemctl restart ssh`: aplica el cambio. La sesión de administración no se corta, porque entra con clave.
- `sshd -T | grep -i passwordauthentication`: muestra la configuración que SSH está usando de verdad: `passwordauthentication yes`.

![Paso 6.1: activación del acceso con contraseña en SSH para poder usar SFTP con web1](imagenes/06_01.png)

**Captura de una conexión FTP.** El tráfico se captura en el cliente con `tcpdump`, usando dos terminales del equipo cliente:

- **Terminal de captura:** ejecuta `tcpdump` y registra los paquetes.
- **Terminal de conexión:** abre la sesión FTP (o SFTP) con el servidor.

En la **terminal de captura**, `sudo tcpdump -i mpqemubrzone1 -n -w ~/ftp.pcap 'host 10.97.0.61 and tcp port 21'` guarda los paquetes en un fichero:

- `-i mpqemubrzone1`: escucha en la interfaz de la red de Multipass, por donde pasa el tráfico entre cliente y servidor.
- `-n`: muestra las IP sin convertirlas en nombres.
- `-w ~/ftp.pcap`: guarda los paquetes en un fichero en lugar de mostrarlos.
- `'host 10.97.0.61 and tcp port 21'`: filtro; solo el canal de control FTP con el servidor.

Mientras, en la **terminal de conexión** se inicia sesión con `ftp 10.97.0.61` como `web1` y se cierra con `bye`.

![Paso 6.2 (terminal de conexión): sesión FTP de web1 durante la captura](imagenes/06_03.png)

Al terminar se detiene la captura con `Ctrl+C` y se lee el fichero: `sudo tcpdump -n -A -r ~/ftp.pcap | grep -E 'USER|PASS|331|230'` (`-r` lee el fichero, `-A` muestra el contenido como texto y `grep` deja solo las líneas del inicio de sesión).

El resultado muestra el diálogo completo **en texto plano**: `USER web1`, `331 Please specify the password.`, **`PASS web1`** y `230 Login successful.` Cualquiera que pueda ver el tráfico de la red obtiene el usuario y la contraseña sin descifrar nada.

![Paso 6.3 (terminal de captura): usuario y contraseña de web1 visibles en texto plano en la captura FTP](imagenes/06_04.png)

**Captura de una conexión SFTP.** Se repite la prueba con SFTP en el puerto 22: en la **terminal de captura**, el mismo `tcpdump` con `-w ~/sftp.pcap` y el filtro `tcp port 22`; en la **terminal de conexión**, `sftp web1@10.97.0.61`:

- **Huella del servidor.** En la primera conexión, el cliente muestra la huella (*fingerprint*) de la clave del servidor (`SHA256:Tuom8wo5…`), que coincide con la del propio servidor (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`). Al responder `yes`, la guarda en `~/.ssh/known_hosts`; en adelante comprueba que no cambia, para detectar si alguien suplanta al servidor.
- Tras la contraseña de `web1`, `pwd` muestra `/home/web1` y no `/`: el enjaulado configurado en vsftpd no afecta a SFTP, que lo gestiona SSH (habría que configurarlo aparte, como se explica en la cuestión 4).
- `ls` muestra el fichero subido por FTP en el paso 5.

![Paso 6.4 (terminal de conexión): sesión SFTP de web1](imagenes/06_06.png)

En la **terminal de captura**, tras `Ctrl+C`, se busca en el fichero con `sudo tcpdump -n -A -r ~/sftp.pcap | grep -E 'web1|SSH-2.0'`:

- `web1` **no aparece**: ni el usuario ni la contraseña son legibles.
- Lo único en texto plano es el saludo inicial, con la versión de SSH de cada extremo (`SSH-2.0-OpenSSH_10.2p1` en el cliente y `SSH-2.0-OpenSSH_9.6p1` en el servidor). Se intercambia antes de acordar el cifrado; a partir de ahí, todo lo que viaja (usuario, contraseña, comandos y ficheros) va cifrado.

![Paso 6.5 (terminal de captura): en la captura SFTP solo se lee la versión de SSH; usuario y contraseña van cifrados](imagenes/06_07.png)

Con la misma red, el mismo usuario y la misma contraseña, FTP expone las credenciales y SFTP no.

---

## Paso 7. Publicar una web por SFTP

> Conectar por SFTP con el mismo usuario y subir un fichero `index.html` al directorio publicado por el servidor web; comprobarlo desde el navegador.

### Respuesta

**Servidor web.** En el servidor se instala Apache (`sudo apt install apache2`), que queda en marcha y publica la carpeta `/var/www/html`.

- `sudo ufw allow 80/tcp`: abre el puerto HTTP en el cortafuegos del servidor para poder ver la web desde el navegador del cliente.
- `ls -ld /var/www/html`: la carpeta pertenece a `root` y a su grupo `root`, con permisos `drwxr-xr-x` (755); solo `root` puede escribir en ella, así que `web1` todavía no podría subir nada.

![Paso 7.1: puerto 80 abierto y permisos iniciales de la carpeta publicada](imagenes/07_02.png)

Para que los usuarios del grupo `webdev` puedan publicar la web:

- `sudo chgrp webdev /var/www/html`: cambia el **grupo** de la carpeta a `webdev`. El propietario sigue siendo `root`, pero los permisos de grupo se aplican ahora a `web1` y `web2`.
- `sudo chmod 2775 /var/www/html`: el propietario y el grupo pueden leer, escribir y entrar (`77`), y el resto solo leer y entrar (`5`), lo que necesita Apache para servir los ficheros. El `2` inicial activa el bit **setgid**: lo que se cree dentro hereda el grupo `webdev`, así que los ficheros que suba un usuario pertenecen al grupo y el otro también los puede modificar.
- `ls -ld`: ahora muestra `drwxrwsr-x root webdev`. La `s` en el lugar de la `x` del grupo indica el setgid activo.

![Paso 7.2: carpeta publicada con grupo webdev y permisos 2775 (setgid)](imagenes/07_03.png)

**Subida por SFTP.** En el cliente se crea un `index.html` sencillo y se conecta con `sftp web1@10.97.0.61`. Ya no se pregunta por la huella, porque está guardada desde el paso 6. Dentro de `sftp` hay dos carpetas de trabajo: la del **servidor** (remota) y la del **equipo cliente** (local). Los comandos con `l` delante actúan sobre la local:

| Servidor (remoto) | Cliente (local) |
|---|---|
| `cd`, `pwd`, `ls` | `lcd`, `lpwd`, `lls` |

`put` sube un fichero de la carpeta local a la remota, y `get` lo descarga.

Durante la subida surgieron dos problemas:

1. **`put ~/index.html` → `No such file or directory`.** El símbolo `~` (la carpeta personal) lo traduce la terminal, no el programa `sftp`, así que dentro de `sftp` no sirve. Con `lpwd` se ve que la carpeta local era `/`; se cambia con `lcd /home/alex` y se sube con `put index.html`.
2. **`dest open … Permission denied`.** En la carpeta ya existía el `index.html` de bienvenida de Apache, que pertenece a `root` con permisos `644`: `web1` no puede **sobrescribir su contenido**. Pero como la carpeta es escribible para el grupo `webdev`, sí puede **renombrarlo**. Con `rename index.html index.html.apache` se conserva la página original como copia y queda libre el nombre `index.html`.

![Paso 7.3: navegación en sftp, error con ~ y permiso denegado al sobrescribir el index.html de root](imagenes/07_04.png)

Tras renombrarlo, el `put` funciona. El nuevo `index.html` es `web1 webdev`: el grupo `webdev` lo hereda por el **setgid** de la carpeta. Sus permisos son `-rw-rw-r--` (664), con escritura también para el grupo, así que `web2` podría modificarlo, y Apache (`www-data`, que cuenta como «otros») puede leerlo.

![Paso 7.4: index.html subido por SFTP con grupo webdev, y la página original conservada como index.html.apache](imagenes/07_05.png)

Desde el navegador del cliente, `http://10.97.0.61` muestra la página subida: Apache la sirve desde `/var/www/html`. El navegador indica «No seguro» porque la web va por HTTP, sin cifrar; la subida, en cambio, se ha hecho cifrada por SFTP.

![Paso 7.5: la página subida por SFTP vista en el navegador del cliente](imagenes/07_06.png)

---

## Paso 8. Cuota de espacio

> Aplicar una cuota de espacio a uno de los usuarios y comprobar qué ocurre al superarla.

### Respuesta

Una **cuota** limita el espacio de disco que puede ocupar un usuario. La controla el sistema de ficheros, no vsftpd, así que se aplica igual por FTP, por SFTP o creando ficheros de cualquier otra forma.

Se instalan las herramientas (`sudo apt install quota linux-modules-extra-$(uname -r)`): el segundo paquete añade módulos del núcleo que no trae la imagen de Multipass, entre ellos el de cuotas (`quota_v2`); `$(uname -r)` es la versión del núcleo en uso.

Las cuotas se activan en las opciones de montaje del disco, en `/etc/fstab`, el fichero que indica cómo se monta cada disco al arrancar. Se añade `usrquota` (cuotas por usuario) a la línea del disco principal (`/`):

- `sed 's/…/&,usrquota/' /etc/fstab`: muestra el resultado **sin modificar** el fichero, para comprobarlo antes. `&` repite el texto encontrado y se le añade `,usrquota`.
- `sudo sed -i.bak …`: aplica el cambio y guarda el original como `/etc/fstab.bak`.
- `diff`: confirma que solo ha cambiado esa línea.

![Paso 8.1: opción usrquota añadida al disco principal en /etc/fstab](imagenes/08_02.png)

Las demás opciones de esa línea ya venían en la imagen de Ubuntu y no se tocan: `discard` libera en el disco virtual el espacio de los ficheros borrados, `commit=30` hace que los cambios se guarden en el disco cada 30 segundos como máximo, y `errors=remount-ro` deja el disco en solo lectura si detecta un error, para no empeorarlo.

Hasta aquí solo se ha preparado el disco para admitir cuotas; **todavía no hay ningún límite**. Para activarlas sin reiniciar:

- `sudo systemctl daemon-reload`: systemd guarda su propia copia de `fstab`; así la relee.
- `sudo mount -o remount /`: vuelve a montar el disco con las opciones nuevas, sin reiniciar.
- `findmnt -no OPTIONS /`: muestra las opciones con las que está montado ahora el disco; ya aparecen `usrquota` (y `quota`).

![Paso 8.2: disco principal montado de nuevo con la opción de cuotas](imagenes/08_03.png)

- `sudo quotacheck -cum /`: recorre el disco, **calcula cuánto ocupa cada usuario** y lo guarda en el fichero de cuotas `/aquota.user`, que crea (`-c`). `-u` indica cuotas de usuario y `-m` evita que intente montar el disco en solo lectura, que en `/` no es posible.
- `sudo quotaon -v /`: activa el control de cuotas: `user quotas turned on`. El aviso previo solo indica que ext4 también tiene una forma más moderna de guardar las cuotas; con la usada aquí funcionan igual.

Ahora el sistema **lleva la cuenta** del espacio de cada usuario, pero todos siguen **sin límite** (0 = ilimitado) hasta que se les asigne uno.

![Paso 8.3: cuotas de usuario calculadas y activadas](imagenes/08_04.png)

**Límite para `web2`.** `sudo setquota -u web2 5120 6144 0 0 /` asigna la cuota al usuario `web2`. Los números son, en orden:

| Valor | Significado |
|---|---|
| `5120` | Límite **blando** de espacio: 5 MB (en KB). Se puede superar durante el periodo de gracia, 7 días |
| `6144` | Límite **duro** de espacio: 6 MB. No se puede superar nunca |
| `0 0` | Límites blando y duro de **número de ficheros**: `0` = sin límite |
| `/` | El **sistema de ficheros** al que se aplica: el disco principal del servidor (`/dev/sda1`). **No** es la carpeta de `web2`: la cuota cuenta todo lo que pertenece a `web2` en ese disco, esté donde esté (su carpeta personal, `/var/www/html`…) |

`sudo quota -vs web2` muestra su uso (20 KB) y los límites asignados (`-s` usa unidades legibles).

![Paso 8.4: cuota de 5 MB (blando) y 6 MB (duro) para web2](imagenes/08_05.png)

**Superar la cuota.** En el cliente, `dd if=/dev/zero of=grande.bin bs=1M count=10` crea un fichero de 10 MB (10 bloques de 1 MB de ceros), más grande que el límite, y se sube como `web2`. Con `lftp` la subida se detenía en torno al 60 % y `lftp` reintentaba indefinidamente, porque el error es de tipo temporal; con el cliente `ftp` el error se ve una sola vez: tras borrar el fichero a medias (`delete`), `put grande.bin` se corta y el servidor responde **`451 Failure writing to local file`**, porque no ha podido seguir escribiendo en su disco. `ls` muestra que `grande.bin` se ha quedado en 6 270 976 bytes, unos 6 MB de los 10: el límite duro.

![Paso 8.5: con ftp, la subida falla al alcanzar la cuota (451) y el fichero queda a medias](imagenes/08_07.png)

En el servidor:

- `sudo quota -vs web2`: el uso es **6144K**, justo el límite duro. El `*` indica que supera el límite blando, y la columna *grace* muestra el tiempo que le queda (**6 días**) para bajar de 5 MB. Si no lo hace, no podrá escribir nada más hasta liberar espacio.
- `sudo repquota -s /`: informe de todos los usuarios del disco. `web2` aparece con `+-`: el `+` indica que supera el límite de espacio y el `-` que no supera el de número de ficheros. El resto de usuarios no tiene límites (`0K`).

![Paso 8.6: web2 en el límite duro, por encima del blando y con 6 días de gracia](imagenes/08_08.png)

---

## Paso 9. Documentación del servicio

> Redactar la documentación del servicio: instalación, parámetros elegidos y su justificación, usuarios creados y procedimiento de alta de un usuario nuevo.

### Respuesta

#### Servicio de transferencia de ficheros de `server-ftp`

**Resumen.** Servidor Ubuntu 24.04 (`10.97.0.61`) con:

- **vsftpd 3.0.5**: FTP en el puerto 21, solo para los usuarios autorizados, enjaulados en su carpeta y con modo pasivo en los puertos 40000-40100.
- **OpenSSH**: SFTP en el puerto 22, el acceso recomendado porque va cifrado.
- **Apache**: publica `/var/www/html` en el puerto 80. Los usuarios del grupo `webdev` pueden publicar en esa carpeta.
- **Cuotas de disco** por usuario.

Todos los comandos se ejecutan en el servidor con un usuario con `sudo`.

**1. Instalación**

```bash
# Servicios
sudo apt update
sudo apt install vsftpd apache2 quota linux-modules-extra-$(uname -r)

# Configuración de vsftpd (copia de seguridad antes de editar)
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.original
sudo nano /etc/vsftpd.conf                    # añadir el bloque de parámetros del apartado 2
printf 'web1\nweb2\n' | sudo tee /etc/vsftpd.userlist
sudo systemctl restart vsftpd

# SFTP con contraseña (la imagen de nube solo admite claves)
sudo sed -i 's/^PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
sudo sshd -t && sudo systemctl restart ssh

# Cortafuegos (el 22 antes de activarlo)
sudo ufw allow 22/tcp
sudo ufw allow 21/tcp
sudo ufw allow 40000:40100/tcp
sudo ufw allow 80/tcp
sudo ufw enable

# Carpeta publicada, compartida por el grupo webdev
sudo groupadd webdev
sudo chgrp webdev /var/www/html
sudo chmod 2775 /var/www/html

# Cuotas de usuario en el disco principal
sudo sed -i.bak 's/discard,commit=30,errors=remount-ro/&,usrquota/' /etc/fstab
sudo systemctl daemon-reload
sudo mount -o remount /
sudo quotacheck -cum /
sudo quotaon -v /
```

Los usuarios (`web1`, `web2`…) se crean después con el procedimiento del apartado 4.

Comprobaciones: `systemctl status vsftpd ssh apache2`, `sudo ss -lntp` (puertos 21, 22 y 80), `sudo ufw status` y `sudo repquota -s /`.

**2. Parámetros elegidos y su justificación** (añadidos al final de `/etc/vsftpd.conf`)

| Parámetro | Valor | Justificación |
|---|---|---|
| `anonymous_enable` | `NO` (por defecto) | Sin acceso anónimo: solo usuarios identificados |
| `local_enable` | `YES` (por defecto) | Acceso con los usuarios del sistema |
| `userlist_enable`, `userlist_file`, `userlist_deny` | `YES`, `/etc/vsftpd.userlist`, `NO` | Lista blanca: solo entran por FTP los usuarios de la lista, aunque el servidor tenga más (`ubuntu`, `root`…). Se comprueba antes de pedir la contraseña |
| `write_enable` | `YES` | Los usuarios necesitan subir y gestionar sus ficheros |
| `local_umask` | `022` | Lo subido queda con permisos 644, legible por Apache |
| `chroot_local_user` | `YES` | Cada usuario queda enjaulado en su carpeta y no puede recorrer el resto del servidor |
| `allow_writeable_chroot` | `YES` | Necesario para enjaular a usuarios que pueden escribir en su propia carpeta |
| `pasv_enable`, `pasv_min_port`, `pasv_max_port` | `YES`, `40000`, `40100` | Modo pasivo, el que funciona con clientes detrás de cortafuegos o NAT, con un rango fijo para poder abrirlo en el cortafuegos |

Otros parámetros: `PasswordAuthentication yes` en SSH, para permitir SFTP con contraseña, y `usrquota` en `/etc/fstab`, para activar las cuotas.

**3. Usuarios y permisos**

| Usuario | Grupos | Carpeta | Cuota | Acceso |
|---|---|---|---|---|
| `web1` | `web1`, `webdev` | `/home/web1` (750) | Sin límite | FTP (enjaulado), SFTP |
| `web2` | `web2`, `webdev` | `/home/web2` (750) | 5 MB blando / 6 MB duro | FTP (enjaulado), SFTP |
| `web3` | `web3`, `webdev` | `/home/web3` (750) | 5 MB blando / 6 MB duro | FTP (enjaulado), SFTP |
| `ubuntu` | administración (`sudo`) | `/home/ubuntu` | Sin límite | Solo SSH con clave; no puede usar FTP |

- Cada carpeta personal es `750`: los usuarios no pueden ver los ficheros de los demás.
- `/var/www/html` es `root:webdev` con `2775`: todos los miembros de `webdev` pueden publicar, y lo que creen hereda el grupo `webdev` (bit setgid). Apache (`www-data`) solo lee.

**4. Procedimiento de alta de un usuario nuevo**

Ejemplo con `web3`:

```bash
sudo useradd -m -s /bin/bash -G webdev web3      # usuario, carpeta, shell válida y grupo común
sudo passwd web3                                 # contraseña
echo 'web3' | sudo tee -a /etc/vsftpd.userlist   # añadirlo a la lista blanca de FTP (-a: sin borrar los demás)
sudo setquota -u web3 5120 6144 0 0 /            # cuota: 5 MB blando, 6 MB duro
```

No hace falta reiniciar vsftpd: la lista blanca se lee en cada conexión.

![Paso 9.1: alta del usuario web3: creación, contraseña, lista blanca y cuota](imagenes/09_01.png)

Comprobación en el servidor: `web3` pertenece a `webdev`, su carpeta es `750`, figura en la lista blanca y tiene su cuota.

![Paso 9.2: comprobación del alta de web3](imagenes/09_02.png)

Comprobación desde el cliente: `web3` inicia sesión por FTP (`230 Login successful`) y está enjaulado (`pwd` → `/`).

![Paso 9.3: web3 accede por FTP y queda enjaulado en su carpeta](imagenes/09_03.png)

Para dar de **baja** a un usuario: quitarlo de `/etc/vsftpd.userlist` y ejecutar `sudo userdel -r usuario`, que borra también su carpeta.

---

## Cuestiones

### 1. ¿Por qué el modo pasivo obliga a abrir un rango de puertos y el activo no?

Porque en cada modo es una máquina distinta la que **abre la conexión de datos**, y un cortafuegos solo deja pasar las conexiones **entrantes** que se han permitido expresamente.

- En **modo pasivo**, el cliente pide `EPSV`/`PASV`, el servidor abre un puerto para esa transferencia y se lo comunica (`229 … (|||40077|)`), y es el **cliente** quien se conecta a él. Para el servidor es una conexión **entrante**, a un puerto que cambia en cada transferencia. Por eso hay que fijar un rango (`pasv_min_port=40000`, `pasv_max_port=40100`) y abrirlo en el cortafuegos del servidor (`ufw allow 40000:40100/tcp`). Sin rango fijo, vsftpd elegiría cualquier puerto alto y no habría forma de abrirlo.
- En **modo activo**, el cliente envía `EPRT`/`PORT` con su IP y un puerto suyo, y es el **servidor** quien se conecta al cliente desde su puerto 20. Para el servidor es una conexión **saliente**, y `ufw` permite por defecto todo lo que sale; por eso no hubo que abrir nada en el servidor.

El precio del modo activo lo paga el cliente: esa conexión es entrante **para él**. En el paso 4, con el cortafuegos del cliente desactivado el modo activo funcionó, y al activarlo falló con `425 Failed to establish connection`, mientras que el pasivo siguió funcionando. Como casi todos los clientes están detrás de un cortafuegos o de un router con NAT, el modo pasivo es el que se usa en la práctica, y por eso el servidor tiene que abrir el rango.

---

### 2. ¿Qué diferencia hay entre FTPS y SFTP? ¿Cuál elegirías para un servidor accesible desde Internet y por qué?

Aunque los nombres se parecen, son protocolos distintos:

| | FTPS | SFTP |
|---|---|---|
| Qué es | **FTP de siempre cifrado con TLS** (el mismo cifrado que HTTPS) | Un **subsistema de SSH**: no tiene nada que ver con FTP |
| Servidor | Un servidor FTP con TLS activado (en vsftpd, `ssl_enable=YES` y un certificado) | El servidor SSH (`sshd`); no hace falta vsftpd |
| Puertos | Los de FTP: 21 de control más los de datos (rango pasivo) | Uno solo: el **22** |
| Identidad del servidor | Certificado TLS, firmado por una autoridad o autofirmado | Clave del servidor y su huella (`known_hosts`) |
| Autenticación | Usuario y contraseña (o certificado de cliente) | Contraseña o **par de claves** |

Para un servidor accesible desde Internet elegiría **SFTP**:

- **Un solo puerto**, el 22. FTPS arrastra el problema de los puertos de FTP: hay que abrir un rango, y con el canal cifrado los cortafuegos y routers con NAT no pueden leer qué puerto se negocia, lo que complica aún más el modo pasivo.
- **Ya está instalado** en cualquier servidor Linux administrado por SSH: menos servicios expuestos y menos configuración.
- Permite autenticación **por clave**, mucho más robusta que la contraseña frente a ataques de fuerza bruta.
- En el paso 6 se comprobó que todo va cifrado: en la captura solo se lee la versión de SSH.

FTPS tiene sentido para mantener un servicio FTP ya existente o para clientes que solo saben usar FTP.

---

### 3. ¿Qué riesgo concreto has demostrado con la captura de tráfico del paso 6?

Que con FTP **las credenciales viajan en texto plano**. Capturando el tráfico del puerto 21 con `tcpdump` desde una máquina de la misma red se leen directamente `USER web1` y **`PASS web1`**, aunque el cliente `ftp` mostrara `PASS XXXX` en pantalla. Igual de visibles quedan los comandos y el contenido de los ficheros transferidos.

Cualquiera que pueda ver el tráfico (otro equipo en la misma wifi, un equipo intermedio de la red, el proveedor) obtiene usuario y contraseña sin descifrar nada. Y el riesgo va más allá del FTP: `web1` es un **usuario del sistema**, así que esa contraseña también sirve para entrar por SSH/SFTP y modificar la web publicada.

Con SFTP, en la misma prueba, `web1` no aparecía en ningún paquete: solo era legible el intercambio de versiones de SSH, previo al cifrado.

---

### 4. ¿Qué aporta el enjaulado del usuario y qué podría hacer sin él?

El enjaulado (`chroot_local_user=YES`) hace que la carpeta personal del usuario sea la raíz (`/`) de su sesión FTP: no puede salir de ella. Se comprobó en los pasos 4 y 5: `pwd` devuelve `/` aunque el usuario está en `/home/web1`, y `cd /etc` responde `550 Failed to change directory`, porque fuera de la jaula no existe nada para él.

Aporta **aislamiento**: cada usuario solo ve y maneja sus propios ficheros, aunque el servidor aloje otros servicios o webs, y limita los daños si su contraseña cae en malas manos (como se demostró en el paso 6, con FTP es fácil).

Sin enjaulado, el único límite serían los permisos de Linux, y el usuario podría:

- **Recorrer todo el sistema de ficheros** del servidor (`/etc`, `/var`, `/home`…) y conocer su estructura, sus usuarios y su software.
- **Descargar cualquier fichero legible por todos**: `/etc/passwd` (lista de usuarios del sistema), ficheros de configuración de servicios, código de otras aplicaciones o webs con permisos de lectura para «otros».
- **Escribir** en cualquier carpeta con permisos para él, por ejemplo modificar ficheros de otra web del grupo.

No podría leer `/home/web2`, cuyos permisos `750` lo impiden, ni `/etc/shadow`, que solo lee `root`.

El enjaulado de vsftpd no se aplica a SFTP, como se vio en el paso 6 (`pwd` → `/home/web1`). Para SFTP habría que configurarlo aparte en SSH (`Match User` + `ChrootDirectory`).

---

### 5. Enumera tres desventajas de desplegar una web subiendo los ficheros a mano por FTP.

1. **No queda registro ni control de versiones.** No se sabe qué cambió, cuándo ni por qué. El registro de vsftpd solo dice que alguien subió un fichero. Si algo deja de funcionar, no hay forma sencilla de **volver a la versión anterior**: en el paso 7 hubo que renombrar a mano el `index.html` de Apache para no perderlo.
2. **Es propenso a errores e inconsistencias.** Hay que acordarse de subir todos los ficheros modificados, en el orden correcto y a la carpeta correcta. Mientras se suben, la web queda **a medias**, con unos ficheros nuevos y otros viejos. Si la transferencia se corta, como pasó en el paso 8 al llegar a la cuota (`grande.bin` se quedó en 6 MB de 10), queda un fichero incompleto. Y es fácil subir de más (ficheros de configuración local, copias, dependencias) o de menos.
3. **Es inseguro y no se puede automatizar bien.** Con FTP plano las credenciales viajan en claro (paso 6). Además, depende de que una persona lo haga a mano cada vez, sin pruebas previas: nada comprueba que lo subido funcione antes de publicarlo. Un despliegue con control de versiones y un pipeline, como el de la Práctica 2, sube siempre lo mismo, de la misma forma y solo si las pruebas pasan.

Otras: los permisos de los ficheros dependen del cliente y del servidor (644 por FTP con `local_umask=022` y 664 por SFTP en esta práctica), y es difícil coordinar a varias personas que suben a la vez.
