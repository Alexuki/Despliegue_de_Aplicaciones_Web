# Práctica 1 — Servidor de transferencia de ficheros

## Desarrollo

1. Instalar `vsftpd`, comprobar que el servicio está activo y que escucha en el puerto 21.
2. Crear dos usuarios de sistema, `web1` y `web2`, con su directorio propio, y un grupo común. Documentar los permisos asignados.
3. Configurar `/etc/vsftpd.conf`: desactivar el acceso anónimo, permitir la escritura a los usuarios locales, enjaularlos en su directorio y activar el modo pasivo con un rango de puertos.
4. Abrir en el cortafuegos el puerto 21 y el rango pasivo, y comprobar la conexión en modo activo y en modo pasivo, documentando la diferencia.
5. Repetir la conexión con un cliente de línea de comandos (`ftp` o `lftp`) y con uno gráfico (FileZilla o WinSCP).
6. Capturar tráfico con `tcpdump` o Wireshark durante una conexión FTP y localizar la contraseña en texto plano. Repetir con SFTP y comprobar que ya no se ve.
7. Conectar por SFTP con el mismo usuario y subir un fichero `index.html` al directorio publicado por el servidor web; comprobarlo desde el navegador.
8. Aplicar una cuota de espacio a uno de los usuarios y comprobar qué ocurre al superarla.
9. Redactar la documentación del servicio: instalación, parámetros elegidos y su justificación, usuarios creados y procedimiento de alta de un usuario nuevo.

## Cuestiones para la memoria

1. ¿Por qué el modo pasivo obliga a abrir un rango de puertos y el activo no?
2. ¿Qué diferencia hay entre FTPS y SFTP? ¿Cuál elegirías para un servidor accesible desde Internet y por qué?
3. ¿Qué riesgo concreto has demostrado con la captura de tráfico del paso 6?
4. ¿Qué aporta el enjaulado del usuario y qué podría hacer sin él?
5. Enumera tres desventajas de desplegar una web subiendo los ficheros a mano por FTP.

## Entregable

Memoria con los ficheros de configuración, las capturas de cada comprobación (incluidas las dos capturas de tráfico), el procedimiento documentado del paso 9 y las respuestas a las cinco cuestiones.
