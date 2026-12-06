# Actividad 3 — Arquitecturas web y servidores de aplicaciones

**Duración:** 3 sesiones.

**Centro y módulo:** IES San Clemente · 2026/2027 · 22MP0614 Despliegue de Aplicaciones Web · UD1 Arquitecturas Web.

**Criterios:** CA1.7, CA1.8, CA3.1.

**Objetivo:** Analizar los distintos modelos de arquitectura web, la estructura de una aplicación y los servicios de un servidor de aplicaciones.

**Desarrollo:**

1. Estudio de los apartados 8 a 11 de la unidad.
2. Elegir tres aplicaciones web reales y determinar con evidencias a qué modelo responde cada una (MPA, SPA, SSR o PWA): número de documentos HTML solicitados al navegar, presencia de peticiones asíncronas, existencia de service worker y de fichero de manifiesto, y cabecera `Server` de la respuesta.
3. Para cada una, deducir y justificar qué infraestructura mínima exigiría su despliegue: servidor web, servidor de aplicaciones, base de datos y elementos intermedios.
4. Examinar por dentro un artefacto de despliegue: descomprimir un fichero WAR o el directorio `dist/` de una SPA compilada y describir su estructura y sus recursos.
5. Elaborar una tabla con los requisitos de implantación (sistema operativo, dependencias, puertos, recursos y seguridad) de una aplicación a elegir entre un CMS WordPress, una SPA con API en Node.js o una aplicación Jakarta EE.

**Entregable:** Documento técnico con la tabla comparativa de las tres aplicaciones y sus evidencias, el análisis del artefacto y la tabla de requisitos de implantación.

---

## 1. Modelos y conceptos

Una **MPA** (*Multi-Page Application*) solicita normalmente un documento HTML para cada navegación entre páginas. El servidor puede generarlo dinámicamente o entregar archivos estáticos. Puede usar JavaScript y peticiones asíncronas en partes de la página: estas no la convierten automáticamente en SPA.

Una **SPA** (*Single-Page Application*) carga una aplicación inicial y actualiza la interfaz en el cliente, habitualmente sin solicitar un documento completo para cada cambio de vista. Puede cargar datos mediante `fetch` o `XMLHttpRequest`, aunque una SPA sencilla puede guardar su estado solo en el navegador. Una recarga o navegación externa sí puede solicitar otro documento.

**SSR** (*Server-Side Rendering*) significa que el HTML se genera en el servidor antes de enviarlo. La página puede funcionar después como MPA o incorporar JavaScript que la **hidrate** y permita navegación de tipo SPA. Recibir HTML con contenido no prueba por sí solo SSR: también puede ser HTML estático o generado durante la compilación.

Una **PWA** (*Progressive Web App*) añade capacidades web progresivas, como instalación o funcionamiento con conectividad limitada. El manifiesto aporta metadatos de instalación; un *service worker* puede interceptar peticiones y gestionar cachés. Su presencia no demuestra por sí sola que todas las páginas funcionen sin conexión. PWA puede combinarse con MPA, SPA o SSR; no son categorías excluyentes.

### Servidor web y servidor de aplicaciones

El **servidor web** recibe HTTP y puede entregar archivos estáticos, terminar TLS y actuar como proxy inverso. Ejemplos: Nginx y Apache HTTP Server. Un **servidor de aplicaciones** ejecuta la lógica de negocio y ofrece servicios al código, como gestión de peticiones, sesiones, acceso a recursos, seguridad o transacciones, según el producto y perfil instalado.

Por ejemplo, Tomcat es principalmente un contenedor de servlets y JSP, no una implementación completa de todos los servicios de Jakarta EE; WildFly y GlassFish son ejemplos de servidores de aplicaciones con perfiles Jakarta EE más amplios. Node.js con Express puede implementar una API, aunque no sea un servidor Jakarta EE.

## 2. Comparativa de aplicaciones reales

Observaciones realizadas el 6 de diciembre de 2026. La cabecera `Server` corresponde a la respuesta pública examinada y puede identificar un proxy o una CDN, no el software de origen. Los resultados dependen de la ruta, la sesión, la caché y los cambios de cada sitio.

| Aplicación | Modelo razonado | Documentos HTML y peticiones asíncronas observados | Service worker y manifiesto | `Server` observado |
| --- | --- | --- | --- | --- |
| [Wikipedia](https://es.wikipedia.org/wiki/HTTP) | MPA; el HTML recibido contiene el artículo. No se demuestra SSR frente a una copia en caché o HTML pregenerado con esta prueba. | Al abrir las rutas HTTP y HTTPS se observaron dos solicitudes de documento, una por ruta. No se observó ninguna petición `fetch`/XHR en ese recorrido; esto no demuestra que nunca las use. | En el artículo HTTP no se observó registro de service worker ni enlace a manifiesto en el contexto examinado. | `ATS/9.2.16` en `www.wikipedia.org`; no se extrapola necesariamente a `es.wikipedia.org`. |
| [TodoMVC React](https://todomvc.com/examples/react/dist/) | SPA de renderizado en cliente: el HTML inicial contiene un elemento `#root` y carga el paquete de React. | Una solicitud de documento en la carga inicial; `learn.json` se solicitó mediante XHR. Esta petición corresponde al panel informativo, no demuestra una API de tareas. | Sin manifiesto enlazado ni service worker registrado en el contexto examinado. | `GitHub.com`. |
| [web.dev](https://web.dev/) | Sitio con capacidades PWA y navegación basada en documentos en las rutas probadas. El HTML con contenido no basta para afirmar SSR. | La portada y el artículo `source-maps` solicitaron documentos separados; además se observaron peticiones asíncronas, por ejemplo `POST /_d/profile/user`. La portada tuvo una redirección previa. | Manifiesto `/_pwa/web/manifest.json` y service worker registrado con alcance `https://web.dev/`. No se ha comprobado el funcionamiento sin conexión. | `Google Frontend` en la respuesta pública de la portada consultada con curl. |

Para medirlo personalmente: abrir **Red**, activar **Conservar registro**, desactivar la caché, recargar y navegar. Filtrar por **Doc** para contar documentos principales y distinguirlos de redirecciones e `iframe`; filtrar por **Fetch/XHR** para ver llamadas asíncronas. Seleccionar el documento principal y consultar su cabecera `Server`. En **Aplicación / Application**, revisar **Manifest** y **Service Workers**, indicando si hay registros anteriores en el perfil. Una ventana o perfil limpio reduce interferencias.

![Artículo HTTPS de Wikipedia](imagenes/01-wikipedia-navegador.png)

*Paso 2. Wikipedia: artículo HTTPS mostrado tras acceder a la ruta examinada.*

![TodoMVC en el navegador](imagenes/02-todomvc-navegador.png)

*Paso 2. TodoMVC React cargado en el navegador: se observa la interfaz de la aplicación. Esta imagen no demuestra por sí sola las peticiones de red ni el service worker.*

![Artículo de web.dev](imagenes/03-webdev-navegador.png)

*Paso 2. web.dev: artículo sobre mapas de origen mostrado después de abrir la portada.*

**Capturas pendientes, paso 2:** para cada sitio, capturar el registro de Red durante el recorrido, las cabeceras del documento y los paneles de manifiesto y service worker. Añadir a cada imagen un pie con el sitio, la ruta, el paso y lo que demuestra. La captura anterior no sustituye estas evidencias.

## 3. Infraestructura mínima deducida

Lo siguiente es una **propuesta técnica razonada**, no una afirmación sobre la infraestructura privada real. Una misma aplicación puede alojarse en un servidor único, en contenedores o en servicios gestionados.

| Aplicación | Servidor web o frontal | Ejecución de aplicación | Datos | Intermediarios |
| --- | --- | --- | --- | --- |
| Wikipedia | Un servidor HTTP para entregar artículos, recursos estáticos y HTTPS. | Para una wiki editable, un entorno que ejecute MediaWiki y PHP. | Una base de datos compatible para artículos y usuarios y almacenamiento de archivos para imágenes. | Proxy inverso y caché recomendables; CDN y balanceador necesarios solo si se justifican por carga y disponibilidad. |
| TodoMVC React | Un servidor HTTP estático para HTML, CSS, JS y JSON, con HTTPS. | No se requiere servidor de aplicaciones para una demo exclusivamente local; el navegador ejecuta React. | Almacenamiento local del navegador para tareas en una versión que lo implemente; no requiere base de datos de servidor para el caso local. | Sin intermediarios obligatorios; CDN o proxy son opcionales. Analítica y `learn.json` no implican una API de tareas. |
| web.dev | Un servidor HTTP estático capaz de servir páginas, recursos, manifiesto y script del service worker. | Una copia estática de los artículos observados no necesita backend; perfiles o contenido dinámico sí necesitarían lógica de aplicación. | Sin base de datos para una copia estática; para perfiles y contenido mutable, una base de datos o servicio de almacenamiento. | TLS y, opcionalmente, caché/CDN. El service worker es código del cliente, no un sustituto del servidor. |

En los tres casos, el despliegue debe contemplar nombres DNS, certificados, actualizaciones, registros y copias de seguridad cuando existan datos persistentes. Para demostrar la infraestructura real harían falta documentación del operador o acceso autorizado al sistema.

## 4. Análisis de un artefacto WAR

Se ha examinado el archivo [miapp.war](../Práctica_02/Actividades/miapp.war) existente en la práctica anterior, mediante la siguiente orden ejecutada desde la raíz del repositorio:

```bash
unzip -l 'UD01/Práctica_02/Actividades/miapp.war'
```

Resultado del listado:

```text
Length    Name
   219    index.jsp
     0    WEB-INF/
    25    estatica.html
  1341    context.xml
  2848    tomcat-users.xml
```

| Elemento | Función y observaciones |
| --- | --- |
| `index.jsp` | Página JSP procesada por un contenedor compatible, que produce una respuesta HTML. |
| `estatica.html` | Recurso estático servido sin ejecutar lógica JSP. |
| `WEB-INF/` | Directorio reservado de la aplicación web: sus contenidos no se sirven directamente por URL. En este archivo está vacío; no se ha observado `web.xml`, clases ni bibliotecas dentro de él. |
| `context.xml` | Archivo XML situado en la raíz del WAR; no hay que confundirlo con `META-INF/context.xml`, ubicación especial para la configuración de contexto de Tomcat. |
| `tomcat-users.xml` | Archivo XML en la raíz del WAR. La configuración de usuarios de Tomcat suele gestionarse fuera del artefacto, en el directorio de configuración del servidor. |

Un WAR es un archivo ZIP con estructura convencional. Para extraerlo en un directorio de trabajo elegido, tras revisar su contenido, puede usarse `unzip archivo.war -d directorio`; `unzip -l` permite inspeccionarlo sin extraerlo. Las clases suelen ir en `WEB-INF/classes/` y las dependencias en `WEB-INF/lib/`, pero no son obligatorias en todos los WAR. Tomcat puede desplegarlo copiándolo a `webapps/`, sujeto a su configuración y compatibilidad.

**Seguridad:** los archivos de la raíz pueden quedar accesibles como recursos públicos, según la configuración del contenedor. Antes de desplegar, revisar y retirar del artefacto archivos de configuración ajenos a la aplicación y cualquier credencial o dato sensible; no publicar `tomcat-users.xml`. El listado no demuestra por sí solo si el archivo contiene credenciales válidas ni cómo está configurado el servidor.

![Listado del WAR en consola](imagenes/04-war-consola.png)

*Paso 4. El comando unzip muestra el contenido de miapp.war, incluidos la JSP, el HTML y los archivos XML de su raíz.*

## 5. Requisitos de implantación: SPA con API Node.js

Ejemplo propuesto: frontend React compilado, API Express y PostgreSQL. Las cifras de recursos son una estimación inicial para un entorno pequeño, no mínimos universales; deben ajustarse con pruebas de carga.

| Aspecto | Requisito o decisión de implantación |
| --- | --- |
| Sistema operativo | Linux con soporte y actualizaciones, por ejemplo Ubuntu Server LTS; también es posible usar otro sistema compatible o contenedores. |
| Dependencias | Node.js en una versión LTS compatible con la aplicación, npm y dependencias fijadas en el archivo de bloqueo. Nginx para servir el frontend y actuar como proxy; PostgreSQL para persistencia. Compilar la SPA con el comando definido por el proyecto. |
| Distribución | Publicar el directorio generado por la compilación, instalar la API con sus dependencias de producción y ejecutar migraciones de base de datos antes de servir tráfico. |
| Puertos | `443/TCP` público para HTTPS; `80/TCP` opcional para redirigir a HTTPS y validar certificados. API en `127.0.0.1:3000` y PostgreSQL en `127.0.0.1:5432` o en una red privada; no exponerlos a Internet. |
| Recursos | Punto de partida orientativo en un único servidor de pruebas: 2 vCPU, 2–4 GB de RAM y 20 GB de disco SSD. Reservar espacio adicional para datos, copias y registros; medir y ajustar. |
| Red y proxy | DNS del dominio, certificado válido y proxy inverso que envíe `/api/` a Node.js. Configurar el fallback a `index.html` para rutas de la SPA sin interceptar las rutas de API ni ocultar errores de recursos. |
| Seguridad | Actualizar sistema y dependencias; usuario sin privilegios para Node; firewall; secretos fuera del código; TLS; cabeceras seguras; validación de entradas y consultas parametrizadas; autenticación y autorización cuando procedan. Configurar CORS solo para orígenes permitidos si frontend y API tienen distinto origen. |
| Operación | Ejecutar la API como servicio supervisado, registrar y monitorizar errores y disponibilidad, automatizar copias de PostgreSQL y ensayar su restauración. Planificar despliegue, migraciones y reversión. |

Una SPA no necesita una base de datos por definición: se incluye aquí porque **esta aplicación de ejemplo** necesita persistencia compartida. Tampoco es obligatorio usar Nginx: un servicio estático y un proxy equivalentes pueden cumplir la misma función.

## Fuentes

- [MDN: aplicaciones web progresivas](https://developer.mozilla.org/es/docs/Web/Progressive_web_apps).
- [MDN: service workers](https://developer.mozilla.org/es/docs/Web/API/Service_Worker_API).
- [Documentación de Apache Tomcat](https://tomcat.apache.org/tomcat-10.1-doc/).
- [Jakarta EE: especificaciones](https://jakarta.ee/specifications/).
- [Node.js: versiones y calendario](https://nodejs.org/en/about/previous-releases).
- [MediaWiki: requisitos](https://www.mediawiki.org/wiki/Manual:Installation_requirements).