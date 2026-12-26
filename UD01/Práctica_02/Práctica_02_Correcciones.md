# Práctica 02: correcciones

## 1. Ficheros de configuración dentro del WAR (paso 3)

### Qué pasa

En la captura del paso 3 (`03_01.png`), el `zip` añade dos ficheros que no forman parte de la aplicación:

```text
updating: index.jsp (deflated 24%)
updating: WEB-INF/ (stored 0%)
updating: estatica.html (stored 0%)
  adding: context.xml (deflated 42%)
  adding: tomcat-users.xml (deflated 60%)
```

### Por qué pasa

- `zip -r ../miapp.war .` empaqueta **todo** lo que hay en el directorio actual (`~/miapp`).
- En un primer intento de la práctica, el paso 5 se hizo desde `~/miapp`. Ahí, `docker cp tomcat-lab:... .` copió `tomcat-users.xml` y `context.xml` en `~/miapp`, porque `.` es el directorio actual.
- Al repetir la práctica, esos ficheros seguían en `~/miapp`. Además `miapp.war` ya existía, y por eso sale `updating:` en vez de `adding:` en los ficheros de la app.

Las fechas de los ficheros en `~/miapp` lo confirman: los dos XML son del 29 de septiembre y las páginas, del 8 de octubre.

### Por qué es un problema

Tomcat sirve como contenido estático todo lo que está en la raíz del WAR. Solo `WEB-INF/` y `META-INF/` están protegidos. Con este WAR desplegado, cualquiera podría descargar este fichero:

```text
http://localhost:8080/miapp/tomcat-users.xml
```

Ese fichero contiene el usuario `admin` y la contraseña `1234` del Manager.

### Corrección

```bash
cd ~/miapp
rm context.xml tomcat-users.xml
rm -f ../miapp.war          # para que zip cree el WAR de cero
zip -r ../miapp.war .
```

La salida correcta solo debe mostrar `adding:` en `index.jsp`, `WEB-INF/` y `estatica.html`. Después se vuelve a desplegar el WAR (paso 4) y se repite la captura `03_01.png`.

### Cómo evitarlo

- En el paso 5, haz los `docker cp` desde `~` (como en las capturas `05_02.png` y `05_06.png`) o desde una carpeta de trabajo aparte, nunca desde la carpeta de la aplicación.
- Antes de empaquetar, comprueba el contenido con `ls -la` y, después, con `unzip -l ../miapp.war`.
