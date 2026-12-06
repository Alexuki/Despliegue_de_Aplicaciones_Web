# Actividad 2 — Protocolo HTTP

**Duración:** 3 sesiones.

**Centro y módulo:** IES San Clemente · 2026/2027 · 22MP0614 Despliegue de Aplicaciones Web · UD1 Arquitecturas Web.

**Criterio:** CA1.2.

**Objetivo:** Comprender el funcionamiento del protocolo HTTP, sus métodos, sus códigos de estado y la diferencia con HTTPS.

**Desarrollo:**

1. Estudio del apartado 7 de la unidad.
2. Abrir las herramientas de desarrollador del navegador, en la pestaña Red, sobre un sitio real y registrar el método, el código de estado, la versión del protocolo, el tipo de contenido y el tamaño de cinco peticiones distintas.
3. Repetir la captura de una petición desde la línea de comandos con `curl -v` y comparar las cabeceras obtenidas con las del navegador.
4. Provocar deliberadamente un error 404 y un error 405 y documentar la respuesta del servidor.
5. Comprobar el certificado TLS de un sitio HTTPS: autoridad emisora, vigencia, algoritmo y versión de TLS negociada.

**Entregable:** Informe con las capturas realizadas, la tabla de peticiones analizadas y una explicación razonada de cada código de estado obtenido.

---

## 1. Fundamentos de HTTP

**HTTP** (Hypertext Transfer Protocol) es un protocolo de aplicación basado en el intercambio de mensajes entre un cliente y un servidor. El navegador envía una **petición** con un método, una URL, cabeceras y, en ocasiones, un cuerpo. El servidor responde con un **código de estado**, cabeceras y, cuando procede, un cuerpo con HTML, JSON, imágenes u otros datos.

HTTP es **sin estado**: cada petición se interpreta por sí misma. Una aplicación puede mantener una sesión mediante cookies o credenciales, pero esa continuidad la añade la aplicación, no el protocolo por sí solo.

En HTTP/1.1 los mensajes se expresan mediante líneas de texto; HTTP/2 los transporta en tramas binarias y permite multiplexar varias peticiones en una conexión. HTTP/3 usa QUIC sobre UDP. Las herramientas de desarrollo muestran una representación legible de las cabeceras incluso cuando el protocolo las transmite en otro formato.

### Métodos habituales

| Método | Uso habitual | Propiedades relevantes |
| --- | --- | --- |
| `GET` | Obtener una representación de un recurso. | Seguro e idempotente: repetirlo no debería modificar el estado del servidor. |
| `HEAD` | Obtener las cabeceras que corresponderían a un `GET`, sin cuerpo de respuesta. | Seguro e idempotente. |
| `POST` | Enviar datos para su procesamiento o crear un recurso. | No es necesariamente seguro ni idempotente. |
| `PUT` | Crear o sustituir la representación de un recurso identificado por la URL. | Idempotente, aunque no seguro. |
| `PATCH` | Aplicar una modificación parcial. | No es necesariamente idempotente. |
| `DELETE` | Solicitar la eliminación de un recurso. | Idempotente en cuanto al efecto solicitado; las respuestas sucesivas pueden variar. |
| `OPTIONS` | Consultar las opciones de comunicación admitidas. | Puede intervenir en las comprobaciones CORS del navegador. |

**Seguro** significa que el cliente no solicita una modificación del estado; **idempotente**, que repetir la petición tiene el mismo efecto previsto que ejecutarla una vez. Esto no impide efectos secundarios como registrar accesos.

### Familias de códigos de estado

| Familia | Significado | Ejemplos |
| --- | --- | --- |
| `1xx` | Información provisional. | `100 Continue`. |
| `2xx` | Petición procesada correctamente. | `200 OK`, `201 Created`, `204 No Content`. |
| `3xx` | Redirección o respuesta relacionada con la caché. | `301`, `302`, `304 Not Modified`. |
| `4xx` | La petición no puede satisfacerse en las condiciones enviadas. | `400`, `401`, `403`, `404`, `405`. |
| `5xx` | Error del servidor o de un intermediario. | `500`, `502`, `503`. |

`401` suele indicar que falta autenticación válida; `403`, que el servidor rechaza la operación. `404` indica que no se encuentra la representación o que el servidor no quiere revelar su existencia. `405` significa que el servidor reconoce el método, pero no lo admite para ese recurso; la cabecera `Allow` enumera los métodos permitidos.

## 2. Análisis de peticiones

En Firefox o Chrome, abrir el sitio elegido, pulsar `F12` y seleccionar **Red / Network**. Activar la conservación del registro si se va a navegar entre páginas, recargar y seleccionar cinco filas diferentes. Mostrar la columna **Protocolo** si no aparece y consultar **Cabeceras / Headers** para método, estado y `Content-Type`.

El tamaño transferido por la red puede ser distinto del tamaño del recurso una vez descomprimido. También puede aparecer una respuesta servida desde caché; conviene desactivar la caché mientras se registra la actividad y anotar qué tamaño se está usando.

### Cinco peticiones de TodoMVC

En una carga de `https://todomvc.com/examples/react/dist/` observada el 6 de diciembre de 2026, el navegador solicitó los siguientes recursos. El tamaño indicado es el cuerpo codificado comunicado por el navegador; no incluye cabeceras y no es el tamaño descomprimido.

| Recurso | Método | Estado | HTTP | Tipo de contenido | Cuerpo codificado |
| --- | --- | --- | --- | --- | --- |
| `/examples/react/dist/` | GET | 200 | 2 | `text/html; charset=utf-8` | 393 bytes |
| `/examples/react/dist/app.bundle.js` | GET | 200 | 2 | `application/javascript; charset=utf-8` | 75994 bytes |
| `/examples/react/dist/app.css` | GET | 200 | 2 | `text/css; charset=utf-8` | 2355 bytes |
| `/examples/react/dist/base.js` | GET | 200 | 2 | `application/javascript; charset=utf-8` | 1734 bytes |
| `/learn.json` | GET | 200 | 2 | `application/json; charset=utf-8` | 9520 bytes |

El documento HTML carga JavaScript y CSS; `learn.json` se solicita de forma asíncrona. Los cinco `200` indican respuestas satisfactorias. El HTML se recibió comprimido con gzip: sus 393 bytes codificados se convierten en 645 bytes al descomprimirlo. También se observó un `404` para `/favicon.ico`: falta ese recurso concreto, pero esto no impide que la aplicación principal funcione.

![Pestaña Red de TodoMVC sin caché](imagenes/01-red-todomvc-sin-cache.png)

*Paso 2. Primera carga de TodoMVC con Disable cache: todas las peticiones llegan del servidor con 200, con su tipo, tamaño y tiempo.*

La columna *Size* de Chrome incluye las cabeceras de la respuesta, por eso es algo mayor que el cuerpo codificado de la tabla (0,7 kB frente a 393 bytes en el documento). Los recursos `analytics.js`, `collect` y `js?id=…` son de Google Analytics y no forman parte de la aplicación.

### Segunda carga: respuestas desde la caché

Al recargar sin desactivar la caché, cambian los estados y los tamaños:

![Pestaña Red de TodoMVC con caché](imagenes/02-red-todomvc-con-cache.png)

*Paso 2. Segunda carga de TodoMVC con la caché activa: recursos servidos desde la caché de disco, revalidaciones con 304 y peticiones de analítica.*

- **`(disk cache)`** (`app.css`, `analytics.js`): el navegador usa su copia local sin contactar con el servidor. El `200` aparece en gris porque es el estado guardado, no una respuesta nueva.
- **`304 Not Modified`** (`base.js`, `learn.json`): el navegador pregunta si su copia sigue siendo válida (`If-None-Match` con el `ETag`) y el servidor contesta que sí, sin cuerpo; por eso solo se transfieren unos 0,1 kB de cabeceras.
- **`collect` y `js?id=…`**: peticiones de Google Analytics. El `204 No Content` indica que el servidor procesó el envío y no tiene cuerpo que devolver.

## 3. Comparación del navegador con curl

Se repite en terminal la petición del documento principal de TodoMVC:

```bash
curl -sv -o /dev/null https://todomvc.com/examples/react/dist/
```

| Parte del comando | Significado |
| --- | --- |
| `-s` (*silent*) | Oculta la barra de progreso de la descarga, que se mezclaría con el resto de la salida. |
| `-v` (*verbose*) | Muestra todo el proceso: resolución DNS, conexión, negociación TLS y cabeceras enviadas y recibidas. `-sv` es `-s` y `-v` juntas. |
| `-o /dev/null` | Guarda el cuerpo de la respuesta (el HTML) en `/dev/null`, un «fichero» que lo descarta, para que no tape las cabeceras. |
| `2>&1` | curl escribe la información de `-v` en la salida de errores; esto la une a la salida normal para poder pasarla por una tubería (`\|`). |
| `sed -n '1,/Established connection/p'` | Muestra desde la primera línea hasta la que contiene *Established connection*: la parte de conexión y TLS. |
| `sed -n '/using HTTP\/2/,$p'` | Muestra desde *using HTTP/2* hasta el final (`$`): la parte HTTP. `\/` es una barra escapada dentro del patrón. |

La salida completa ocupa unas 85 líneas; por eso se muestra en dos capturas con `sed`, cada una con una mitad. Cada línea empieza por un símbolo: `*` es información de curl, `>` una cabecera enviada, `<` una cabecera recibida, y `}` / `{` indican bloques de datos enviados o recibidos.

| Dato | Navegador (Chrome) | curl 8.18.0 |
| --- | --- | --- |
| Protocolo y estado | `HTTP/2 200` | `HTTP/2 200` |
| `User-Agent` | El de Chrome | `curl/8.18.0` |
| `Accept` | Tipos orientados a documentos (`text/html`…) | `*/*` |
| `Accept-Encoding` | `gzip, deflate, br, zstd` | No se envía |
| `Content-Encoding` recibido | `gzip` | No aparece: cuerpo sin comprimir |
| `Content-Length` | 393 bytes | 645 bytes |
| `Server` y `Content-Type` | `GitHub.com`, `text/html; charset=utf-8` | Iguales |

El servidor y el recurso son los mismos; cambian las cabeceras de petición. Como curl no anuncia que acepte compresión, el servidor le envía el HTML sin comprimir (645 bytes), mientras que al navegador se lo envía en gzip (393 bytes, que al descomprimir vuelven a ser 645).

![Cabeceras de respuesta en el navegador](imagenes/03-cabeceras-respuesta-navegador.png)

*Paso 3. Cabeceras de respuesta del documento en Chrome: 200 OK, Content-Encoding gzip, Content-Length 393, Server GitHub.com y Vary: Accept-Encoding.*

![Cabeceras de petición en el navegador](imagenes/04-cabeceras-peticion-navegador.png)

*Paso 3. Cabeceras de petición del navegador: GET, Accept orientado a documentos, Accept-Encoding con gzip, deflate, br y zstd, y User-Agent de Chrome. Como esta carga se hizo con la caché activa, también envía If-None-Match e If-Modified-Since para revalidar su copia. Los valores de las cookies de analítica se han difuminado.*

![curl: conexión y TLS](imagenes/05-curl-conexion-tls.png)

*Paso 3. Primera parte de curl -v: resuelve todomvc.com, negocia TLS 1.3 (Client hello, Server hello, certificado…), comprueba el certificado de Let's Encrypt y acuerda HTTP/2 mediante ALPN (curl ofrece h2 y http/1.1; el servidor acepta h2).*

![curl: petición y respuesta HTTP](imagenes/06-curl-peticion-respuesta.png)

*Paso 3. Segunda parte de curl -v: la petición GET enviada (líneas >) sin Accept-Encoding, y la respuesta HTTP/2 200 (líneas <) sin Content-Encoding y con content-length 645, es decir, sin comprimir.*

### ¿Las respuestas viajan siempre comprimidas?

No. La compresión del cuerpo se negocia en cada petición: el cliente anuncia en `Accept-Encoding` los formatos que acepta y el servidor decide. Si comprime, lo indica con `Content-Encoding` (aquí `gzip`); `Vary: Accept-Encoding` avisa a las cachés de que la respuesta depende de esa cabecera. **Sin `Content-Encoding`, el cuerpo viaja sin comprimir.** Tampoco se suelen comprimir formatos que ya lo están (JPEG, PNG, WebP, woff2, zip) ni respuestas muy pequeñas: el SVG del logo de TodoMVC llega con `gzip`, pero el PNG del logo de Wikipedia llega sin `Content-Encoding`.

Las cabeceras de HTTP/2 y HTTP/3 se comprimen siempre (HPACK, QPACK), pero eso forma parte del protocolo y no tiene relación con `Content-Encoding`, que solo afecta al cuerpo.

### ¿Cómo se comprueba?

- **En el navegador:** en Red, abrir la petición y buscar `content-encoding` en las cabeceras de respuesta. También se puede comparar el tamaño transferido con el del recurso (en Chrome, con *Big request rows* activado, la columna *Size* muestra los dos).
- **En terminal:** pedir compresión y mirar las cabeceras de respuesta (`--compressed` pide compresión, `-D -` escribe las cabeceras de respuesta en pantalla y `grep -i` busca sin distinguir mayúsculas):

```bash
curl --compressed -s -o /dev/null -D - https://todomvc.com/examples/react/dist/ | grep -i content-encoding
```

### ¿curl no comprime nunca?

Por defecto, no: no envía `Accept-Encoding` y el servidor responde sin comprimir. Con `--compressed` envía `Accept-Encoding: deflate, gzip, br, zstd` y, al recibir la respuesta comprimida, la descomprime automáticamente. Si la cabecera se añade a mano (`-H 'Accept-Encoding: gzip'`), el servidor también comprime, pero curl entrega los bytes en gzip tal cual, sin descomprimir.

## 4. Errores 404 y 405

Para solicitar una ruta inexistente y observar estado, cabeceras y cuerpo:

```bash
curl -i https://example.com/nonexistent-activity-404
```

`-i` (*include*) muestra la línea de estado y las cabeceras de la respuesta antes del cuerpo.

La respuesta observada fue `404`: el servidor no encontró la ruta solicitada. El contenido devuelto puede ser una página de error o una representación genérica; el estado, no el aspecto de la página, determina el resultado HTTP.

![Respuesta 404 en consola](imagenes/07-404-consola.png)

*Paso 4. La petición de una ruta inexistente devuelve HTTP 404, junto con las cabeceras y el cuerpo de la respuesta.*

Para enviar un método no admitido al recurso `/get` de httpbin:

```bash
curl -i -X POST https://httpbin.org/get
```

`-X POST` cambia el método de la petición (por defecto, curl usa `GET`).

La respuesta observada fue `HTTP/2 405` con `allow: GET, HEAD, OPTIONS` y `content-type: text/html`. `POST` está reconocido como método HTTP, pero no figura entre los admitidos para este recurso. `Allow` se refiere a ese recurso, no necesariamente a todo el servidor. Un `404` para otra ruta no demuestra por sí mismo un `405`.

![Respuesta 405 en consola](imagenes/08-405-consola.png)

*Paso 4. El servidor rechaza POST con HTTP 405 y la cabecera Allow indica los métodos admitidos.*

### Códigos de estado obtenidos

| Código | Dónde apareció | Explicación |
| --- | --- | --- |
| `200 OK` | Documento y recursos de TodoMVC; `curl` sobre el documento. | La petición se atendió y la respuesta lleva el recurso en el cuerpo. |
| `204 No Content` | Envío de Google Analytics (`collect`). | Se procesó correctamente, pero no hay cuerpo que devolver. |
| `304 Not Modified` | `base.js` y `learn.json` en la segunda carga. | La copia en caché del navegador sigue siendo válida; el servidor no reenvía el cuerpo. |
| `404 Not Found` | `/favicon.ico` de TodoMVC y la ruta inventada de example.com. | El servidor no encuentra ningún recurso en esa ruta. |
| `405 Method Not Allowed` | `POST` sobre `httpbin.org/get`. | La ruta existe, pero no admite ese método; `Allow` indica los que sí admite. |

`(disk cache)` no es un código de estado: indica que el navegador ni siquiera hizo la petición y usó su copia local.

## 5. HTTPS y certificado TLS

**HTTPS** utiliza HTTP sobre TLS. TLS cifra la comunicación en tránsito, protege su integridad y autentica el servidor mediante un certificado cuya cadena y nombre deben verificarse. No garantiza que el sitio sea fiable ni protege los datos una vez procesados por los extremos.

Se ha comprobado el certificado de `https://httpbin.org/get` con `curl -v`, OpenSSL y el visor de certificados del navegador:

| Dato | Resultado observado |
| --- | --- |
| Nombre común del certificado | `httpbin.hbin02.postmanlabs.com` |
| Autoridad emisora | Let's Encrypt, `CN=YE2` |
| Vigencia | Del 5 de noviembre de 2026 a las 19:21:40 GMT al 3 de febrero de 2027 a las 19:21:39 GMT |
| TLS negociado | `TLSv1.3` |
| Suite de cifrado negociada | `TLS_AES_256_GCM_SHA384` |
| Clave del servidor mostrada por curl | `id-ecPublicKey`; intercambio de claves `x25519` |
| Algoritmo de firma del certificado | `ecdsa-with-SHA384`, comprobado con OpenSSL |

```bash
curl -v -o /dev/null https://httpbin.org/get 2>&1 | grep -Ei 'SSL connection|subject:|issuer:|start date:|expire date:|verified'
```

`grep -Ei` filtra la salida de `-v`: `-E` permite varias alternativas separadas por `|` y `-i` ignora mayúsculas.

![Versión TLS y certificado con curl](imagenes/09-tls-consola.png)

*Paso 5. curl muestra la versión TLS negociada, el emisor y la vigencia; la salida se filtra con grep para destacar esos datos.*

La suite negociada, el algoritmo de la clave pública y el algoritmo de firma del certificado son datos diferentes. curl no muestra el algoritmo de firma; para verlo se usa OpenSSL, que descarga el certificado y lo decodifica:

```bash
openssl s_client -connect httpbin.org:443 -servername httpbin.org </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates -text | grep -m 6 -E 'subject=|issuer=|notBefore|notAfter|Signature Algorithm|Public Key Algorithm'
```

| Parte del comando | Significado |
| --- | --- |
| `openssl s_client -connect httpbin.org:443` | Abre una conexión TLS con el servidor, en el puerto 443. |
| `-servername httpbin.org` | Indica el dominio (SNI) para que el servidor presente el certificado correcto. |
| `</dev/null` | No envía nada, así que la conexión se cierra al terminar la negociación. |
| `2>/dev/null` | Descarta los mensajes de diagnóstico. |
| `openssl x509 -noout` | Lee el certificado recibido sin volver a imprimirlo en formato PEM. |
| `-subject -issuer -dates -text` | Muestra el titular, el emisor, las fechas de validez y el certificado completo decodificado. |
| `grep -m 6 -E '…'` | Se queda con las 6 primeras líneas que coinciden con alguno de los datos buscados. |

![Algoritmos del certificado con OpenSSL](imagenes/10-certificado-consola.png)

*Paso 5. OpenSSL examina el certificado presentado; grep selecciona el emisor, la vigencia y los algoritmos de firma y clave pública.*

En el navegador, los mismos datos se ven al pulsar el icono de la izquierda de la barra de direcciones, después *La conexión es segura* y *El certificado es válido*:

![Visor de certificados de Chrome](imagenes/11-certificado-navegador.png)

*Paso 5. Visor de certificados de Chrome: emitido para httpbin.hbin02.postmanlabs.com por Let's Encrypt (YE2). Las fechas aparecen en hora local (UTC+1): 20:21:40 equivale a las 19:21:40 GMT que muestran curl y OpenSSL.*

Los certificados se renuevan, así que estos datos cambiarán con el tiempo; además, un proxy de inspección TLS podría presentar otro emisor. No debe usarse `curl -k`, que desactiva la verificación del certificado.

## Fuentes

- [MDN: descripción general de HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Overview).
- [MDN: métodos de petición HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Reference/Methods).
- [MDN: códigos de estado HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Reference/Status).
- [MDN: cabecera Content-Encoding](https://developer.mozilla.org/es/docs/Web/HTTP/Reference/Headers/Content-Encoding).
- [curl: documentación de la línea de comandos](https://curl.se/docs/manpage.html).
- [httpbin: servicio de pruebas HTTP](https://httpbin.org/).