# Práctica 1 — Servidor de transferencia de ficheros

| **Alumno** | Alejandro Martínez Corral |
|---|---|
| **Módulo** | Despliegue de Aplicaciones Web |
| **Unidad** | UD2 Despliegue en el entorno de desarrollo |
| **Entorno** | Servidor: VM Ubuntu 24.04 `server-ftp` (Multipass), IP `10.97.0.61` · Cliente: Ubuntu 26.04 (equipo anfitrión) |

---

## Entorno de trabajo

El servidor es una máquina virtual creada con Multipass y el equipo anfitrión hace de cliente. Al ser máquinas distintas se pueden comparar los modos activo y pasivo a través de la red.

![Entorno: la VM server-ftp en marcha con la IP 10.97.0.61](imagenes/00_02.png)

### Datos de la práctica

| Dato | Valor |
|---|---|
| Servidor | VM `server-ftp`, IP `10.97.0.61`, vsftpd 3.0.5 |
| Cliente | Equipo anfitrión, IP `10.97.0.1` en la red de Multipass |
| Puertos abiertos en el servidor | 22 (SSH/SFTP), 21 (control FTP), 40000-40100 (datos en modo pasivo), 80 (HTTP) |

| Usuario | Contraseña (de laboratorio) | Para qué |
|---|---|---|
| `web1` | `web1` | Usuario FTP, grupo `webdev` |
| `web2` | `web2` | Usuario FTP, grupo `webdev` |
| `web3` | `web3` | Usuario FTP, grupo `webdev` (alta en el paso 9) |
| `ubuntu` | *(bloqueada)* | Administración: se entra con `multipass shell`. No puede usar FTP |

Equivalencia entre las rutas que ve `web1` y las reales del servidor:

| Lo que ve `web1` | Ruta real |
|---|---|
| Por FTP: `/` | `/home/web1` (está enjaulado en su carpeta) |
| Por FTP: `/etc` | No existe para él: está fuera de la jaula |
| Por SFTP: `/home/web1`, `/var/www/html` | Las mismas: por SFTP no está enjaulado |

---

## Paso 1. Instalación de vsftpd

> Instalar `vsftpd`, comprobar que el servicio está activo y que escucha en el puerto 21.

### Respuesta

Se entra en el servidor con `multipass shell server-ftp`. El prompt `ubuntu@server-ftp` indica que los comandos se ejecutan en él.

![Paso 1.1: acceso a la terminal del servidor](imagenes/01_01.png)

Se instala con `sudo apt update` y `sudo apt install vsftpd`.

![Paso 1.2: instalación de vsftpd](imagenes/01_03.png)

- `systemctl status vsftpd`: el servicio está en marcha (`active (running)`) y arranca con el sistema (`enabled`).
- `sudo ss -lntp`: muestra los puertos TCP en escucha. La línea `*:21` con `vsftpd` confirma que escucha en el puerto 21.

![Paso 1.3: vsftpd activo y escuchando en el puerto 21](imagenes/01_04.png)

---

## Paso 2. Usuarios, grupo y permisos

> Crear dos usuarios de sistema, `web1` y `web2`, con su directorio propio, y un grupo común. Documentar los permisos asignados.

### Respuesta

- `sudo groupadd webdev`: crea el grupo común.
- `sudo useradd -m -s /bin/bash -G webdev web1`: crea el usuario con su carpeta personal (`-m`), una shell válida (`-s`, vsftpd la exige) y lo añade al grupo (`-G`). Igual para `web2`.
- `sudo passwd web1`: le asigna la contraseña.

![Paso 2.1: creación del grupo webdev, de los usuarios web1 y web2 y de sus contraseñas](imagenes/02_01.png)

Permisos asignados:

| Elemento | Permisos | Significado |
|---|---|---|
| `/home/web1` y `/home/web2` | `drwxr-x---` (750) | El propietario tiene control total, su grupo puede leer y entrar, y el resto no tiene acceso. `web1` no puede ver los ficheros de `web2`, ni al revés |
| Grupo `webdev` | Miembros: `web1` y `web2` | Se usa en el paso 7 para compartir la carpeta de la web |

Ubuntu 24.04 crea las carpetas personales con 750, así que no hubo que cambiarlos. Se comprueba con `id` (grupos del usuario), `getent group` (miembros del grupo) y `ls -ld` (permisos).

![Paso 2.2: usuarios, grupo y permisos 750 de las carpetas personales](imagenes/02_02.png)

---

## Paso 3. Configuración de vsftpd

> Configurar `/etc/vsftpd.conf`: desactivar el acceso anónimo, permitir la escritura a los usuarios locales, enjaularlos en su directorio y activar el modo pasivo con un rango de puertos.

### Respuesta

Se guarda una copia de la configuración original y se muestran solo sus opciones activas (`grep` descarta los comentarios y las líneas vacías). El acceso anónimo ya viene desactivado (`anonymous_enable=NO`) y los usuarios locales ya pueden entrar (`local_enable=YES`).

![Paso 3.1: copia de seguridad y opciones activas de la configuración original](imagenes/03_01.png)

Con `sudo nano /etc/vsftpd.conf` se añade al final lo que falta:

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

| Lo que se pide | Opciones |
|---|---|
| Sin acceso anónimo | `anonymous_enable=NO` (por defecto) |
| Escritura de los usuarios locales | `local_enable=YES` (por defecto) y `write_enable=YES`. `local_umask=022` fija los permisos de lo que se sube |
| Enjaulado | `chroot_local_user=YES`. `allow_writeable_chroot=YES` lo permite aunque el usuario pueda escribir en su carpeta |
| Modo pasivo con rango | `pasv_enable=YES`, `pasv_min_port` y `pasv_max_port` |
| *(Añadido)* Solo usuarios autorizados | `userlist_enable=YES`, `userlist_file` y `userlist_deny=NO` |

#### Dónde se añaden los usuarios autorizados

Los usuarios no se escriben en `vsftpd.conf`. Ese fichero solo indica, con `userlist_file`, dónde está la lista: **`/etc/vsftpd.userlist`**, un fichero de texto del servidor con **un nombre de usuario por línea**. No contiene contraseñas, porque son los usuarios del sistema creados en el paso 2. Con `userlist_deny=NO` funciona como lista blanca: solo entran por FTP los que figuran en ella.

Se crea con `web1` y `web2` mediante esta orden:

```bash
printf 'web1\nweb2\n' | sudo tee /etc/vsftpd.userlist
```

`printf` escribe un nombre por línea y `sudo tee` lo guarda en el fichero, que queda así:

```text
web1
web2
```

Para añadir otro usuario más adelante se agrega una línea, con `sudo nano /etc/vsftpd.userlist` o con `echo 'web3' | sudo tee -a /etc/vsftpd.userlist` (paso 9). La `-a` añade al final; sin ella se borraría la lista anterior.

Por último, `sudo systemctl restart vsftpd` aplica la nueva configuración y `systemctl status` confirma que el servicio arranca sin errores.

![Paso 3.2: creación de la lista de usuarios y reinicio del servicio con la nueva configuración](imagenes/03_02.png)

---

## Paso 4. Cortafuegos y modos activo y pasivo

> Abrir en el cortafuegos el puerto 21 y el rango pasivo, y comprobar la conexión en modo activo y en modo pasivo, documentando la diferencia.

### Respuesta

**Cortafuegos del servidor.** Se abren los puertos 21 (control FTP) y 40000-40100 (datos en modo pasivo). Antes de activarlo se permite también el 22 (SSH), porque sin él se perdería el acceso de administración.

![Paso 4.1: reglas del cortafuegos del servidor para SSH, FTP y el rango pasivo](imagenes/04_01.png)

**Modo pasivo.** Se conecta desde el cliente con `ftp -d 10.97.0.61`. La opción `-d` muestra los comandos enviados (`--->`) y las respuestas del servidor:

| Comando | Respuesta | Significado |
|---|---|---|
| (conexión) | `220` | Servicio listo |
| `USER web1` | `331` | Usuario aceptado, falta la contraseña |
| `PASS XXXX` | `230` | Sesión iniciada |
| `EPSV` | `229 … (\|\|\|40077\|)` | Modo pasivo: el servidor espera la conexión de datos en su puerto 40077 |
| `LIST` | `150` y `226` | Empieza y termina el envío del listado |

![Paso 4.2: conexión e inicio de sesión de web1 con el diálogo FTP visible](imagenes/04_02.png)

El **cliente** es quien abre la conexión de datos, hacia un puerto del rango 40000-40100.

![Paso 4.3: listado en modo pasivo (EPSV, puerto 40077)](imagenes/04_03.png)

**Modo activo.** Se activa con `passive off`. El cliente envía `EPRT |1|10.97.0.1|33653|`, es decir, su IP y un puerto suyo, y es el **servidor** quien abre la conexión de datos hacia él.

![Paso 4.4: listado en modo activo (EPRT con la IP y el puerto del cliente)](imagenes/04_04.png)

**Prueba con el cortafuegos del cliente activado.** El modo activo ha funcionado porque el cliente no tenía cortafuegos. Se activa con su política por defecto, que bloquea las conexiones entrantes, y solo con las reglas que la VM necesita para tener red (DNS, DHCP y salida a Internet).

![Paso 4.5: cortafuegos del cliente activado con las reglas mínimas para la red de la VM](imagenes/04_05.png)

El **modo activo falla**: el servidor intenta conectarse al cliente, el cortafuegos lo bloquea y, tras la espera, responde `425 Failed to establish connection`.

![Paso 4.6: el modo activo falla con el cortafuegos del cliente activo (425)](imagenes/04_06.png)

El **modo pasivo funciona**, porque la conexión la inicia el cliente y su cortafuegos permite las salientes.

![Paso 4.7: el modo pasivo funciona con el mismo cortafuegos](imagenes/04_07.png)

**Diferencia entre los dos modos:**

| | Modo pasivo | Modo activo |
|---|---|---|
| Quién abre la conexión de datos | El **cliente**, hacia el servidor | El **servidor**, hacia el cliente |
| Puerto de datos | Uno del servidor (rango 40000-40100) | Uno del cliente (aleatorio) |
| Qué cortafuegos hay que abrir | El del **servidor** | El del **cliente** |
| Con un cortafuegos en el cliente | Funciona | Falla (`425`) |

---

## Paso 5. Cliente de consola y cliente gráfico

> Repetir la conexión con un cliente de línea de comandos (`ftp` o `lftp`) y con uno gráfico (FileZilla o WinSCP).

### Respuesta

**Cliente de consola: `lftp`**

- Con `ubuntu`, que no figura en `/etc/vsftpd.userlist`, el servidor responde `530 Permission denied`: la lista blanca funciona.
- Con `web1` se inicia sesión. `cd /etc` responde `550`: está enjaulado y no puede salir de su carpeta.

![Paso 5.1: usuario fuera de la lista blanca rechazado (530) y web1 enjaulado (550 al intentar salir)](imagenes/05_02.png)

- `put` sube un fichero, así que la escritura está permitida. Queda con permisos `-rw-r--r--` (644), por `local_umask=022`. El propietario se muestra con números (`1001 1002`), el identificador de `web1` y el de su grupo.

![Paso 5.2: subida de un fichero con put y permisos 644](imagenes/05_03.png)

**Cliente gráfico: FileZilla.** En el Gestor de sitios se configura la conexión con `web2`: protocolo FTP, servidor `10.97.0.61`, puerto 21, FTP plano (el servidor no tiene TLS) y modo pasivo.

![Paso 5.3: sitio server-ftp en el Gestor de sitios de FileZilla](imagenes/05_04.png)

Se conecta y se sube `prueba_ftp.txt`. El registro confirma la transferencia, y la ruta remota `/` muestra que `web2` también está enjaulado.

![Paso 5.4: web2 conectado con FileZilla y fichero subido al servidor](imagenes/05_07.png)

---

## Paso 6. Captura de tráfico: FTP frente a SFTP

> Capturar tráfico con `tcpdump` o Wireshark durante una conexión FTP y localizar la contraseña en texto plano. Repetir con SFTP y comprobar que ya no se ve.

### Respuesta

**Preparación.** SFTP funciona sobre SSH, que ya está instalado. La imagen de Multipass solo admite entrar por SSH con clave, y `web1` solo tiene contraseña, así que se cambia `PasswordAuthentication` a `yes` y se reinicia SSH.

![Paso 6.1: activación del acceso con contraseña en SSH para poder usar SFTP con web1](imagenes/06_01.png)

Se usan dos terminales del cliente: la **de captura**, con `tcpdump`, y la **de conexión**, con `ftp` o `sftp`.

**Captura de FTP.** En la terminal de captura se guarda el tráfico del puerto 21 en un fichero:

```bash
sudo tcpdump -i mpqemubrzone1 -n -w ~/ftp.pcap 'host 10.97.0.61 and tcp port 21'
```

`-i` indica la interfaz de red, `-n` muestra las IP sin traducirlas a nombres y `-w` guarda los paquetes. Mientras, en la terminal de conexión se inicia sesión con `web1`.

![Paso 6.2 (terminal de conexión): sesión FTP de web1](imagenes/06_03.png)

Después se lee la captura (`-r`) mostrando su contenido como texto (`-A`) y se filtran las líneas del inicio de sesión. La contraseña aparece **en texto plano**: `USER web1` y **`PASS web1`**.

![Paso 6.3 (terminal de captura): usuario y contraseña de web1 visibles en texto plano en la captura FTP](imagenes/06_04.png)

**Captura de SFTP.** Se repite con el puerto 22 y `sftp web1@10.97.0.61`. En la primera conexión, el cliente pide confirmar la **huella** que identifica al servidor. Al responder `yes` la guarda en `~/.ssh/known_hosts`, y en adelante avisa si cambia, porque otro equipo podría estar suplantándolo.

![Paso 6.4 (terminal de conexión): sesión SFTP de web1](imagenes/06_06.png)

Al buscar en la captura, `web1` **no aparece**. Solo se lee la versión de SSH de cada equipo, que se intercambia antes de empezar a cifrar.

![Paso 6.5 (terminal de captura): en la captura SFTP solo se lee la versión de SSH; usuario y contraseña van cifrados](imagenes/06_07.png)

---

## Paso 7. Publicar una web por SFTP

> Conectar por SFTP con el mismo usuario y subir un fichero `index.html` al directorio publicado por el servidor web; comprobarlo desde el navegador.

### Respuesta

Se instala Apache (`sudo apt install apache2`), que publica la carpeta `/var/www/html`, y se abre el puerto 80. La carpeta es de `root` con permisos 755, así que `web1` todavía no puede escribir en ella.

![Paso 7.1: puerto 80 abierto y permisos iniciales de la carpeta publicada](imagenes/07_02.png)

- `sudo chgrp webdev /var/www/html`: asigna la carpeta al grupo `webdev`, al que pertenecen los usuarios.
- `sudo chmod 2775 /var/www/html`: permite escribir al grupo. El `2` (*setgid*) hace que lo que se cree dentro herede el grupo `webdev`.

![Paso 7.2: carpeta publicada con grupo webdev y permisos 2775 (setgid)](imagenes/07_03.png)

Se conecta con `sftp web1@10.97.0.61` y se sube el fichero. En `sftp`, `cd`, `pwd` y `ls` actúan en el servidor, y `lcd`, `lpwd` y `lls`, en el equipo local. Surgieron dos problemas:

1. **`put ~/index.html` no encuentra el fichero:** `sftp` no traduce `~`. Se cambia la carpeta local con `lcd /home/alex`.
2. **`Permission denied` al subirlo:** ya existía el `index.html` de Apache, que es de `root` y `web1` no puede sobrescribir. Sí puede renombrarlo, porque tiene permiso de escritura en la carpeta, y así se conserva como copia (`index.html.apache`).

![Paso 7.3: navegación en sftp, error con ~ y permiso denegado al sobrescribir el index.html de root](imagenes/07_04.png)

Tras renombrarlo, la subida funciona y el fichero queda como `web1 webdev`.

![Paso 7.4: index.html subido por SFTP con grupo webdev, y la página original conservada como index.html.apache](imagenes/07_05.png)

La página se ve desde el navegador del cliente en `http://10.97.0.61`.

![Paso 7.5: la página subida por SFTP vista en el navegador del cliente](imagenes/07_06.png)

---

## Paso 8. Cuota de espacio

> Aplicar una cuota de espacio a uno de los usuarios y comprobar qué ocurre al superarla.

### Respuesta

Una cuota limita el espacio de disco que puede ocupar un usuario. La aplica el sistema de ficheros, no vsftpd.

**1. Preparar el disco.** Se instalan las herramientas (`sudo apt install quota linux-modules-extra-$(uname -r)`; el segundo paquete añade el módulo de cuotas que le falta a la imagen de Multipass) y se añade la opción `usrquota` al disco principal en `/etc/fstab`. El cambio se hace con `sed`: primero sin `-i`, para ver el resultado, y después con `-i.bak`, que lo aplica y guarda una copia.

![Paso 8.1: opción usrquota añadida al disco principal en /etc/fstab](imagenes/08_02.png)

Se vuelve a montar el disco para aplicar la opción sin reiniciar.

![Paso 8.2: disco principal montado de nuevo con la opción de cuotas](imagenes/08_03.png)

**2. Activar las cuotas.** `quotacheck -cum /` calcula lo que ocupa cada usuario y `quotaon -v /` activa el control. De momento ningún usuario tiene límite.

![Paso 8.3: cuotas de usuario calculadas y activadas](imagenes/08_04.png)

**3. Asignar el límite a `web2`** con `sudo setquota -u web2 5120 6144 0 0 /`:

| Valor | Significado |
|---|---|
| `5120` | Límite blando: 5 MB. Se puede superar durante 7 días (periodo de gracia) |
| `6144` | Límite duro: 6 MB. No se puede superar |
| `0 0` | Sin límite en el número de ficheros |
| `/` | El disco del servidor, no la carpeta del usuario: cuenta todo lo que tenga `web2` en él |

![Paso 8.4: cuota de 5 MB (blando) y 6 MB (duro) para web2](imagenes/08_05.png)

**4. Superar la cuota.** En el cliente se crea un fichero de 10 MB con `dd` y se sube con `web2`. El servidor corta la transferencia con **`451 Failure writing to local file`** y el fichero queda a medias, con unos 6 MB.

![Paso 8.5: la subida falla al alcanzar la cuota (451) y el fichero queda a medias](imagenes/08_07.png)

En el servidor, `quota` muestra `6144K*`: `web2` está en el límite duro y por encima del blando (`*`), con 6 días de gracia. En el informe de `repquota` es el único usuario marcado con `+`.

![Paso 8.6: web2 en el límite duro, por encima del blando y con 6 días de gracia](imagenes/08_08.png)

---

## Paso 9. Documentación del servicio

> Redactar la documentación del servicio: instalación, parámetros elegidos y su justificación, usuarios creados y procedimiento de alta de un usuario nuevo.

### Respuesta

#### 1. Instalación

Todos los comandos se ejecutan en el servidor.

```bash
# Servicios
sudo apt update
sudo apt install vsftpd apache2 quota linux-modules-extra-$(uname -r)

# Grupo y usuarios
sudo groupadd webdev
sudo useradd -m -s /bin/bash -G webdev web1
sudo useradd -m -s /bin/bash -G webdev web2
sudo passwd web1
sudo passwd web2

# Configuración de vsftpd y lista de usuarios autorizados
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.original
sudo nano /etc/vsftpd.conf                    # añadir los parámetros del apartado 2
printf 'web1\nweb2\n' | sudo tee /etc/vsftpd.userlist
sudo systemctl restart vsftpd

# SFTP con contraseña
sudo sed -i 's/^PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
sudo sshd -t && sudo systemctl restart ssh

# Cortafuegos (el 22 antes de activarlo)
sudo ufw allow 22/tcp
sudo ufw allow 21/tcp
sudo ufw allow 40000:40100/tcp
sudo ufw allow 80/tcp
sudo ufw enable

# Carpeta publicada por Apache
sudo chgrp webdev /var/www/html
sudo chmod 2775 /var/www/html

# Cuotas
sudo sed -i.bak 's/discard,commit=30,errors=remount-ro/&,usrquota/' /etc/fstab
sudo systemctl daemon-reload
sudo mount -o remount /
sudo quotacheck -cum /
sudo quotaon -v /
sudo setquota -u web2 5120 6144 0 0 /
```

Para comprobarlo: `systemctl status vsftpd ssh apache2`, `sudo ss -lntp`, `sudo ufw status` y `sudo repquota -s /`.

#### 2. Parámetros elegidos y su justificación

| Parámetro de `/etc/vsftpd.conf` | Valor | Justificación |
|---|---|---|
| `anonymous_enable` | `NO` | Solo entran usuarios identificados |
| `local_enable` | `YES` | Se usan los usuarios del sistema |
| `userlist_enable` | `YES` | Activa la lista de usuarios |
| `userlist_file` | `/etc/vsftpd.userlist` | Fichero donde se escriben los usuarios autorizados |
| `userlist_deny` | `NO` | La lista es blanca: los demás usuarios del servidor no pueden entrar |
| `write_enable` | `YES` | Los usuarios necesitan subir ficheros |
| `local_umask` | `022` | Lo subido queda legible (644) |
| `chroot_local_user` | `YES` | Cada usuario queda enjaulado en su carpeta |
| `allow_writeable_chroot` | `YES` | Permite el enjaulado en una carpeta con escritura |
| `pasv_enable` | `YES` | El modo pasivo funciona con clientes detrás de un cortafuegos |
| `pasv_min_port`, `pasv_max_port` | `40000`, `40100` | Rango fijo, para poder abrirlo en el cortafuegos |

#### 3. Usuarios creados

| Usuario | Grupo común | Carpeta | Cuota | Acceso |
|---|---|---|---|---|
| `web1` | `webdev` | `/home/web1` (750) | Sin límite | FTP y SFTP |
| `web2` | `webdev` | `/home/web2` (750) | 5 MB / 6 MB | FTP y SFTP |
| `web3` | `webdev` | `/home/web3` (750) | 5 MB / 6 MB | FTP y SFTP |

#### 4. Alta de un usuario nuevo

Ejemplo con `web3`:

```bash
sudo useradd -m -s /bin/bash -G webdev web3      # 1. crear el usuario, su carpeta y añadirlo al grupo
sudo passwd web3                                 # 2. asignarle contraseña
echo 'web3' | sudo tee -a /etc/vsftpd.userlist   # 3. añadirlo a la lista de usuarios autorizados
sudo setquota -u web3 5120 6144 0 0 /            # 4. asignarle cuota
```

El paso 3 añade una línea con su nombre al final de `/etc/vsftpd.userlist`; si se omite, el usuario no puede entrar por FTP (`530`). No hace falta reiniciar vsftpd.

![Paso 9.1: alta del usuario web3: creación, contraseña, lista de usuarios y cuota](imagenes/09_01.png)

La comprobación muestra su grupo, los permisos de su carpeta, la lista con los tres usuarios y su cuota.

![Paso 9.2: comprobación del alta de web3 y contenido de /etc/vsftpd.userlist](imagenes/09_02.png)

Desde el cliente, `web3` inicia sesión por FTP y está enjaulado (`pwd` devuelve `/`).

![Paso 9.3: web3 accede por FTP y queda enjaulado en su carpeta](imagenes/09_03.png)

---

## Cuestiones

### 1. ¿Por qué el modo pasivo obliga a abrir un rango de puertos y el activo no?

Porque cambia quién abre la conexión de datos, y el cortafuegos del servidor bloquea por defecto las conexiones entrantes y permite las salientes.

- **Modo pasivo:** el **cliente** se conecta a un puerto del servidor, distinto en cada transferencia. Para el servidor es una conexión **entrante**, así que hay que fijar un rango (40000-40100) y abrirlo en su cortafuegos.
- **Modo activo:** el **servidor** se conecta a un puerto del cliente. Para el servidor es una conexión **saliente**, que ya está permitida, por lo que no hay que abrir nada en él. El problema pasa al cliente: si tiene cortafuegos, la bloquea, como se vio en el paso 4 (`425`).

---

### 2. ¿Qué diferencia hay entre FTPS y SFTP? ¿Cuál elegirías para un servidor accesible desde Internet y por qué?

| | FTPS | SFTP |
|---|---|---|
| Qué es | FTP cifrado con TLS | Transferencia de ficheros sobre SSH; no es FTP |
| Puertos | 21 y un rango para los datos | Solo el 22 |
| Servidor | Uno FTP con certificado | El propio servidor SSH |
| Autenticación | Usuario y contraseña, o certificado | Contraseña o par de claves |

Elegiría **SFTP**: va todo cifrado, solo necesita abrir un puerto, no requiere instalar otro servicio si el servidor ya se administra por SSH y permite entrar con clave en lugar de contraseña.

---

### 3. ¿Qué riesgo concreto has demostrado con la captura de tráfico del paso 6?

Que FTP envía el usuario y la contraseña **sin cifrar**: en la captura se lee directamente `PASS web1`. Cualquiera que pueda ver el tráfico entre el cliente y el servidor consigue las credenciales.

Además, `web1` es un usuario del sistema, así que esa contraseña también sirve para entrar por SFTP y modificar la web publicada. Con SFTP, en la misma prueba, no aparecían ni el usuario ni la contraseña.

---

### 4. ¿Qué aporta el enjaulado del usuario y qué podría hacer sin él?

Aporta **aislamiento**: la carpeta personal pasa a ser la raíz de la sesión FTP y el usuario no puede salir de ella. Se comprobó en el paso 5, donde `cd /etc` respondió `550`.

Sin enjaulado solo lo limitarían los permisos de Linux, y podría:

- Recorrer las carpetas del servidor y conocer su estructura.
- Descargar cualquier fichero legible por todos, como `/etc/passwd` o la configuración de otros servicios.
- Modificar ficheros fuera de su carpeta si tiene permisos, por ejemplo la web de `/var/www/html`.

---

### 5. Enumera tres desventajas de desplegar una web subiendo los ficheros a mano por FTP.

1. **No hay control de versiones:** no queda constancia de qué se cambió ni por qué, y es difícil volver a una versión anterior.
2. **Es propenso a errores:** es fácil olvidar ficheros o subir de más, y si la transferencia se corta la web queda a medias, como ocurrió con el fichero del paso 8.
3. **Es inseguro y manual:** FTP no cifra las credenciales, y nada comprueba que lo subido funcione antes de publicarlo.
