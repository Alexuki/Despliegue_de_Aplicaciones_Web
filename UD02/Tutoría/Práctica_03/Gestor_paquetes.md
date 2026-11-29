# Práctica 03 — Gestores de paquetes (npm y Composer)

## Introducción

Ninguna aplicación web actual se escribe desde cero: se apoya en código de otras librerías y frameworks (**dependencias**). Un **gestor de paquetes** las descarga, las instala y controla sus versiones para que todos los desarrolladores, el servidor de integración y el de producción usen exactamente las mismas, evitando el clásico «en mi máquina funciona».

Cada ecosistema tiene el suyo: npm (también pnpm o yarn) para JavaScript/Node.js, Composer para PHP, pip/uv para Python, Maven/Gradle para Java y apt/dnf para el sistema operativo.

Suelen trabajar con **dos ficheros**, y los dos se suben al repositorio:

- **Manifiesto** (`package.json`, `composer.json`): lo mantiene el equipo (normalmente a través del gestor). Indica qué dependencias usa el proyecto y qué **rango** de versiones acepta de cada una.
- **Fichero de bloqueo** (`package-lock.json`, `composer.lock`): lo genera la herramienta y no se edita a mano. Guarda la versión **exacta** instalada de cada paquete, incluidas las dependencias indirectas (las dependencias de nuestras dependencias), y de dónde se descargó.

La carpeta donde se descargan las dependencias (`node_modules/`, `vendor/`) **no** se sube: se regenera en cualquier equipo a partir de esos dos ficheros.

### Versionado semántico (SemVer)

Las versiones tienen tres números, `MAYOR.MENOR.PARCHE` (por ejemplo, `5.3.0`):

- **MAYOR**: cambios incompatibles con la versión anterior; pueden romper nuestro código.
- **MENOR**: nuevas funcionalidades compatibles con la versión anterior.
- **PARCHE**: corrección de errores, también compatible.

En el manifiesto, el rango se expresa con operadores:

| Rango | Qué acepta | Equivale a |
| --- | --- | --- |
| `^5.3.0` | Versiones menores y parches, sin cambiar la mayor | `>=5.3.0 <6.0.0` |
| `~5.3.0` | Solo parches | `>=5.3.0 <5.4.0` |
| `5.3.0` | Esa versión exacta | `5.3.0` |
| `>=8.2` | Esa versión o cualquier superior | `8.2`, `8.3`, `9.0`... |
| `*` | Cualquier versión | — |

Con versiones `0.x` el circunflejo es más estricto (`^0.2.3` equivale a `>=0.2.3 <0.3.0`), porque antes de la 1.0 cualquier cambio puede ser incompatible. En Composer, la virgulilla con dos cifras (`~5.3`) equivale a `>=5.3 <6.0`.

Aun así, un rango no garantiza nada: un parche mal publicado puede romper la aplicación. Por eso se fija la versión exacta en el fichero de bloqueo, que solo cambia cuando lo decidimos nosotros (con `update`).

En las transcripciones, la línea verde con el símbolo `$` representa el comando escrito y la respuesta aparece a continuación. Los errores se muestran en rojo y los avisos en amarillo. Las salidas largas se abrevian con `...`.

---

## Parte 1: npm (JavaScript / Node.js)

### 1. Crear la carpeta del proyecto

Creamos `tienda_js` dentro de la carpeta de repositorios. npm no necesita Git para funcionar, así que en esta demostración no inicializamos un repositorio; en un proyecto real sí lo haríamos, para versionar el código, el manifiesto y el fichero de bloqueo.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ cd Documentos/</span>
<span style="color:#89d185">$ ls</span>
<span style="color:#569cd6">repos</span>
<span style="color:#89d185">$ cd repos</span>
<span style="color:#89d185">$ ls</span>
<span style="color:#569cd6">OneMoreCoffee  tienda</span>
<span style="color:#89d185">$ mkdir tienda_js</span>
<span style="color:#89d185">$ cd tienda_js/</span></pre>

### 2. Instalar npm

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ npm</span>
No se ha encontrado la orden «npm», pero se puede instalar con:
sudo apt install npm
<span style="color:#89d185">$ sudo apt install npm</span>
[sudo] contraseña para user:
Leyendo lista de paquetes... Hecho
Creando árbol de dependencias... Hecho
...</pre>

`apt` instala npm junto con Node.js, pero las versiones de los repositorios de la distribución suelen ser antiguas: aquí, Node `v18.19.1` y npm `9.2.0` (se comprueban con `node -v` y `npm -v`). Como veremos en el paso 5, algunos paquetes actuales ya exigen Node 20 o superior; en un proyecto real conviene instalar una versión LTS reciente (desde NodeSource o con `nvm`).

### 3. Inicializar el proyecto: `package.json`

`npm init` crea el manifiesto. Sin opciones hace varias preguntas (nombre, versión, descripción...); con `-y` (`--yes`) acepta todos los valores por defecto.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ npm init -y</span>
Wrote to /home/user/Documentos/repos/tienda_js/package.json:

{
  "name": <span style="color:#ce9178">"tienda_js"</span>,
  "version": <span style="color:#ce9178">"1.0.0"</span>,
  "description": <span style="color:#ce9178">""</span>,
  "main": <span style="color:#ce9178">"index.js"</span>,
  "scripts": {
    "test": <span style="color:#ce9178">"echo \"Error: no test specified\" &amp;&amp; exit 1"</span>
  },
  "keywords": [],
  "author": <span style="color:#ce9178">""</span>,
  "license": <span style="color:#ce9178">"ISC"</span>
}</pre>

| Propiedad | Significado |
| --- | --- |
| `name` | Nombre del paquete (en minúsculas y sin espacios). Por defecto, el de la carpeta. |
| `version` | Versión de **nuestro** proyecto, en formato SemVer. |
| `description` | Descripción breve del proyecto. |
| `main` | Punto de entrada: el fichero que se carga cuando otro código importa este paquete. |
| `scripts` | Comandos con nombre que se ejecutan con `npm run <nombre>` (`test` también con `npm test`). El generado solo muestra un error, porque aún no hay tests. |
| `keywords` | Palabras clave para encontrar el paquete en el registro de npm. |
| `author` | Autor del proyecto. |
| `license` | Licencia. `ISC` es una licencia libre y permisiva; es la que npm pone por defecto. |
| `dependencies` | Dependencias de producción. Aparece al instalar la primera (paso 4). |
| `devDependencies` | Dependencias de desarrollo. Aparece al instalar la primera (paso 5). |

### 4. Instalar una dependencia de producción: Express

Express es un framework para crear servidores web con Node. `npm install <paquete>` (abreviado `npm i`) lo descarga del registro de npm, lo añade a `dependencies` y crea o actualiza `package-lock.json`. Si nos equivocamos al escribir el subcomando, npm sugiere el correcto:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ npm intall express</span>
<span style="color:#f48771">Unknown command: "intall"</span>

Did you mean this?
    npm install # Install a package

To see a list of supported npm commands, run:
  npm help
<span style="color:#89d185">$ npm install express</span>

added 65 packages, and audited 66 packages in 2s

30 packages are looking for funding
  run `npm fund` for details

found <span style="color:#89d185">0</span> vulnerabilities</pre>

- `added 65 packages`: Express y todas sus dependencias indirectas.
- `audited 66 packages`: npm revisa la seguridad de todo el árbol (los 65 paquetes más el propio proyecto).
- `looking for funding`: paquetes que aceptan donaciones (`npm fund` los lista). Es solo informativo.
- `found 0 vulnerabilities`: resultado de la auditoría de seguridad (ver paso 8).

En el manifiesto aparece la nueva sección `dependencies`:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ cat package.json</span>
{
  ...
  "license": "ISC",
  <span style="color:#dcdcaa">"dependencies": {
    "express": "^5.3.0"
  }</span>
}</pre>

npm guarda el rango con **circunflejo**: acepta cualquier versión `5.x` igual o superior a `5.3.0`, pero nunca la `6.0.0`, que podría romper la compatibilidad.

Aunque solo pedimos Express, `node_modules` contiene unas 65 carpetas: son sus dependencias (`body-parser`, `cookie`, `debug`...). npm las coloca todas en el primer nivel para no duplicarlas. Gestionar esto a mano sería inviable.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ cd node_modules</span>
<span style="color:#89d185">$ ls</span>
<span style="color:#569cd6">accepts                  fresh              parseurl
body-parser              function-bind      path-to-regexp
bytes                    get-intrinsic      proxy-addr
...
express                  object-inspect     vary
finalhandler             once               wrappy
forwarded                on-finished</span></pre>

### 5. Instalar una dependencia de desarrollo: ESLint

ESLint analiza el código JavaScript para detectar errores y malas prácticas. Solo se usa mientras programamos, así que es una dependencia de **desarrollo**: con `--save-dev` (abreviado `-D`) se guarda en `devDependencies`. Volvemos antes a la raíz del proyecto (en Linux, `cd ..` lleva espacio):

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ cd ..</span>
<span style="color:#89d185">$ npm install --save-dev eslint</span>
npm <span style="color:#dcdcaa">WARN</span> EBADENGINE Unsupported engine {
npm <span style="color:#dcdcaa">WARN</span> EBADENGINE   package: '@eslint/object-schema@3.0.5',
npm <span style="color:#dcdcaa">WARN</span> EBADENGINE   required: { node: '^20.19.0 || ^22.13.0 || &gt;=24' },
npm <span style="color:#dcdcaa">WARN</span> EBADENGINE   current: { node: 'v18.19.1', npm: '9.2.0' }
npm <span style="color:#dcdcaa">WARN</span> EBADENGINE }
...

added 75 packages, and audited 141 packages in 2s

46 packages are looking for funding
  run `npm fund` for details

3 <span style="color:#dcdcaa">moderate</span> severity vulnerabilities

To address all issues (including breaking changes), run:
  npm audit fix --force

Run `npm audit` for details.</pre>

- **EBADENGINE** es un aviso, no un error: varios paquetes de ESLint declaran (en su campo `engines`) que necesitan Node 20.19, 22.13 o 24 en adelante, y tenemos Node 18. La instalación termina, pero el paquete podría fallar al ejecutarse. La solución es actualizar Node (ver paso 2).
- Las 3 vulnerabilidades se analizan en el paso 8.

> En la práctica, el primer intento se lanzó por error desde dentro de `node_modules`. No pasa nada: npm busca hacia arriba el `package.json` más cercano y lo instala en el proyecto igualmente.

El manifiesto separa ahora los dos tipos de dependencias:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ cat package.json</span>
{
  ...
  "dependencies": {
    "express": <span style="color:#ce9178">"^5.3.0"</span>
  },
  "devDependencies": {
    "eslint": <span style="color:#ce9178">"^10.14.0"</span>
  }
}</pre>

- `dependencies`: lo que la aplicación necesita para **ejecutarse**. Va a producción.
- `devDependencies`: lo que solo se necesita para **desarrollar** (linters, tests, compiladores...). No debería llegar al servidor de producción (ver [Parte 3](#parte-3-se-deben-borrar-las-dependencias-de-desarrollo-al-desplegar)).

### 6. El fichero de bloqueo: `package-lock.json`

Comparamos lo que dice cada fichero sobre Express con `grep`: `-m1` se detiene en la primera coincidencia y `-A2` muestra además las 2 líneas siguientes (*after*).

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ grep express package.json</span>
    "<span style="color:#f48771">express</span>": "^5.3.0"
<span style="color:#89d185">$ grep -m1 -A2 '"node_modules/express"' package-lock.json</span>
    <span style="color:#f48771">"node_modules/express"</span>: {
      "version": "5.3.0",
      "resolved": "https://registry.npmjs.org/express/-/express-5.3.0.tgz",</pre>

El manifiesto admite un **rango** (`^5.3.0`); el fichero de bloqueo fija la versión **exacta** (`5.3.0`, sin circunflejo) y la URL de descarga. Sin él, cada `npm install` instalaría la última `5.x` publicada ese día, y cada desarrollador o servidor podría acabar con una versión distinta.

| Propiedad | Significado |
| --- | --- |
| `lockfileVersion` | Formato del fichero (3 en npm 9 o superior). |
| `packages` | Todos los paquetes instalados. La clave es su ruta en `node_modules`; la clave `""` es el propio proyecto. |
| `version` | Versión exacta instalada. |
| `resolved` | URL desde la que se descargó el paquete. |
| `integrity` | Hash (SHA-512) del paquete. Si lo descargado no coincide, npm lo rechaza. |
| `dev` | Vale `true` en los paquetes que solo se usan en desarrollo. |
| `dependencies`, `engines` | Dependencias de ese paquete y versiones de Node que admite. |

Para instalar exactamente lo que dice el fichero de bloqueo se usa `npm ci`: borra `node_modules`, instala las versiones del lock y falla si `package.json` y `package-lock.json` no coinciden. Es el comando que se usa en integración continua y en el despliegue.

### 7. Mantener las dependencias

- `npm outdated`: lista los paquetes desactualizados en tres columnas: `Current` (instalada), `Wanted` (la más alta que permite el rango del manifiesto) y `Latest` (la última publicada). Si no muestra nada, todo está al día.
- `npm update`: actualiza hasta la versión `Wanted` y reescribe el fichero de bloqueo. Respeta el rango, así que nunca cambia de versión mayor; para eso hay que pedirlo expresamente (`npm install express@latest`).
- `npm ls <paquete>`: muestra en qué lugar del árbol de dependencias está un paquete y en qué versión. Sin argumentos lista las dependencias directas; con `--all`, el árbol completo.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ npm ls express</span>
tienda_js@1.0.0 /home/user/Documentos/repos/tienda_js
└── <span style="color:#dcdcaa">express@5.3.0</span></pre>

### 8. Auditoría de seguridad: `npm audit`

`npm audit` compara las versiones del fichero de bloqueo con una base de datos de vulnerabilidades conocidas. No indica si el código funciona o no, sino si alguna librería tiene un **fallo de seguridad** publicado que un atacante podría aprovechar.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ npm audit</span>
# npm audit report

minimatch  7.0.0 - 11.0.0
Severity: <span style="color:#dcdcaa">moderate</span>
minimatch has potential denial of service via globparts amplification - https://github.com/advisories/GHSA-g3hv-75wg-m249
<span style="color:#dcdcaa">fix available</span> via `npm audit fix --force`
Will install eslint@9.39.5, which is a breaking change
<span style="color:#6a9955">node_modules/minimatch</span>
  @eslint/config-array  &gt;=0.23.0
  Depends on vulnerable versions of minimatch
  <span style="color:#6a9955">node_modules/@eslint/config-array</span>
  eslint  &gt;=10.0.0-alpha.0
  Depends on vulnerable versions of @eslint/config-array
  Depends on vulnerable versions of minimatch
  <span style="color:#6a9955">node_modules/eslint</span>

3 <span style="color:#dcdcaa">moderate</span> severity vulnerabilities

To address issues that do not require attention, run:
  npm audit fix

To address all issues (including breaking changes), run:
  npm audit fix --force</pre>

- El paquete vulnerable es `minimatch` (severidad moderada): un patrón preparado puede disparar el consumo de CPU y bloquear el proceso (**denegación de servicio**).
- No lo instalamos nosotros: llega a través de `eslint` → `@eslint/config-array` → `minimatch`. Por eso aparecen 3 paquetes afectados.
- `npm audit fix` solo aplica arreglos **compatibles** con los rangos del manifiesto. En este caso no hay ninguno, así que no lo resuelve.
- `npm audit fix --force` instalaría `eslint@9.39.5`, es decir, **bajaría de versión mayor** (10 → 9): un cambio incompatible. Hay que usarlo con cuidado y revisar el proyecto después.
- Como ESLint es una dependencia de desarrollo, esta vulnerabilidad no llega a producción. `npm audit --omit=dev` audita solo las dependencias de producción (Express se instaló con `found 0 vulnerabilities`).

---

## Parte 2: Composer (PHP)

### 1. Crear la carpeta e instalar Composer

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ mkdir tienda_php</span>
<span style="color:#89d185">$ cd tienda_php/</span>
<span style="color:#89d185">$ composer</span>
No se ha encontrado la orden «composer», pero se puede instalar con:
sudo apt install composer
<span style="color:#89d185">$ sudo apt install composer</span>
[sudo] contraseña para user:
...</pre>

`apt` instala también el intérprete de PHP para línea de comandos si no está; en esta máquina es PHP 8.3 (se comprueba con `php -v`).

### 2. Inicializar un repositorio Git

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ git init</span>
Inicializado repositorio Git vacío en /home/user/Documentos/repos/tienda_php/.git/</pre>

Composer tampoco necesita Git para funcionar, pero `composer init` lo aprovecha: toma el autor de la configuración de Git (`user.name` y `user.email`) y, si la carpeta es un repositorio, ofrece añadir `vendor/` al `.gitignore`.

### 3. Inicializar Composer: `composer init`

`composer init` es un asistente que crea el manifiesto `composer.json`. Pulsando Intro se acepta el valor por defecto que aparece entre corchetes.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ composer init</span>

  <span style="color:#569cd6">Welcome to the Composer config generator</span>

This command will guide you through creating your composer.json config.

Package name (&lt;vendor&gt;/&lt;name&gt;) [<span style="color:#dcdcaa">user/tienda_php</span>]:
Description []:
Author [<span style="color:#dcdcaa">Nombre Apellido &lt;correo@ejemplo.net&gt;</span>, n to skip]:
Minimum Stability []:
Package Type (e.g. library, project, metapackage, composer-plugin) []:
License []:

Define your dependencies.

Would you like to define your dependencies (require) interactively [<span style="color:#dcdcaa">yes</span>]? no
Would you like to define your dev dependencies (require-dev) interactively [<span style="color:#dcdcaa">yes</span>]? no
Add PSR-4 autoload mapping? Maps namespace "User\TiendaPhp" to the entered relative path. [<span style="color:#dcdcaa">src/</span>, n to skip]:

{
    "name": "user/tienda_php",
    "autoload": {
        "psr-4": {
            "User\\TiendaPhp\\": "src/"
        }
    },
    "authors": [
        {
            "name": "Nombre Apellido",
            "email": "correo@ejemplo.net"
        }
    ],
    "require": {}
}

Do you confirm generation [<span style="color:#dcdcaa">yes</span>]?
<span style="color:#6a9955">Generating autoload files
Generated autoload files</span>
Would you like the <span style="color:#6a9955">vendor</span> directory added to your <span style="color:#6a9955">.gitignore</span> [<span style="color:#dcdcaa">yes</span>]?
PSR-4 autoloading configured. Use "<span style="color:#dcdcaa">namespace User\TiendaPhp;</span>" in src/
Include the Composer autoloader with: <span style="color:#dcdcaa">require 'vendor/autoload.php';</span></pre>

- **Package name**: formato `vendor/nombre`. El *vendor* es la organización o el usuario; por defecto, el usuario del sistema (`user`). Podría ser, por ejemplo, `iessanclemente/tienda`.
- **Author**: lo propone a partir de la configuración de Git.
- **Minimum Stability**: estabilidad mínima de los paquetes que aceptamos. Vacío equivale a `stable`; otras opciones son `RC`, `beta`, `alpha` y `dev`.
- **Package Type**: `library` (por defecto) para código reutilizable; `project` para una aplicación.
- **Dependencias interactivas**: respondemos `no` y las añadimos después con `composer require`. Si se responde `yes`, el asistente pide buscar paquetes (en la práctica, el primer intento se canceló con `Ctrl+C` en ese punto).
- **PSR-4 autoload**: asocia el espacio de nombres `User\TiendaPhp` a la carpeta `src/` (ver paso 7).

El asistente ha añadido `vendor/` al `.gitignore`:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ cat .gitignore</span>
/vendor/</pre>

### 4. Requisitos de plataforma: versión de PHP y extensiones

Composer distingue entre **paquetes**, que se descargan en `vendor/`, y **requisitos de plataforma**: la versión de PHP y sus extensiones (`ext-*`). Estos no se instalan: Composer solo comprueba que el sistema los cumple y se niega a instalar paquetes incompatibles con ellos.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ composer require php:"&gt;=8.2"</span>
<span style="color:#6a9955">./composer.json has been updated
Running composer update php
Loading composer repositories with package information
Updating dependencies</span>
Nothing to modify in lock file
<span style="color:#6a9955">Writing lock file
Installing dependencies from lock file (including require-dev)</span>
Nothing to install, update or remove
<span style="color:#6a9955">Generating autoload files</span>
No installed packages - skipping audit.
<span style="color:#89d185">$ composer require ext-pdo</span>
<span style="color:#6a9955">./composer.json has been updated
Running composer update ext-pdo</span>
...
Nothing to install, update or remove
<span style="color:#6a9955">Generating autoload files</span>
No installed packages - skipping audit.
<span style="color:#89d185">$ composer config platform.php 8.2.0</span>
<span style="color:#89d185">$ cat composer.json</span>
{
    "name": "user/tienda_php",
    ...
    "require": {
        "php": <span style="color:#ce9178">"&gt;=8.2"</span>,
        "ext-pdo": <span style="color:#ce9178">"*"</span>
    },
    "config": {
        "platform": {
            "php": <span style="color:#ce9178">"8.2.0"</span>
        }
    }
}</pre>

- `composer require php:">=8.2"`: el proyecto necesita PHP 8.2 o superior. No descarga nada (`Nothing to install`), solo lo anota.
- `composer require ext-pdo`: el proyecto necesita la extensión **PDO** (acceso a bases de datos). `"*"` significa «cualquier versión». Si falta en el sistema, Composer da error al instalar.
- `composer config platform.php 8.2.0`: **no** hace que PHP funcione como la 8.2 (el PHP del equipo sigue siendo 8.3). Lo que hace es que Composer, al elegir versiones de paquetes, actúe como si el sistema tuviera PHP 8.2.0, y solo acepte las compatibles con esa versión. Se usa cuando el equipo de desarrollo tiene un PHP más nuevo que el servidor de producción: así no se cuela un paquete que solo funcionaría en 8.3 o superior. Por eso tiene sentido fijar una versión **igual o inferior** a la instalada; si fuera superior, Composer podría elegir paquetes que no funcionan en nuestro equipo.

### 5. Instalar una dependencia de producción: Monolog

Monolog es una librería para registrar eventos (*logs*) en PHP. `composer require` la añade a `require`, resuelve las versiones, escribe el fichero de bloqueo `composer.lock` y descarga los paquetes en `vendor/`.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ composer require monolog/monolog</span>
<span style="color:#6a9955">./composer.json has been updated
Running composer update monolog/monolog
Loading composer repositories with package information
Updating dependencies
Lock file operations: 2 installs, 0 updates, 0 removals</span>
  - Locking <span style="color:#6a9955">monolog/monolog</span> (<span style="color:#dcdcaa">3.12.1</span>)
  - Locking <span style="color:#6a9955">psr/log</span> (<span style="color:#dcdcaa">3.0.2</span>)
<span style="color:#6a9955">Writing lock file
Installing dependencies from lock file (including require-dev)
Package operations: 2 installs, 0 updates, 0 removals</span>
  - Downloading <span style="color:#6a9955">psr/log</span> (<span style="color:#dcdcaa">3.0.2</span>)
  - Downloading <span style="color:#6a9955">monolog/monolog</span> (<span style="color:#dcdcaa">3.12.1</span>)
  - Installing <span style="color:#6a9955">psr/log</span> (<span style="color:#dcdcaa">3.0.2</span>): Extracting archive
  - Installing <span style="color:#6a9955">monolog/monolog</span> (<span style="color:#dcdcaa">3.12.1</span>): Extracting archive
<span style="color:#6a9955">11 package suggestions were added by new dependencies, use `composer suggest` to see details.
Generating autoload files
1 package you are using is looking for funding.
Use the `composer fund` command to find out more!
No security vulnerability advisories found.</span>
Using version <span style="color:#dcdcaa">^3.12</span> for <span style="color:#6a9955">monolog/monolog</span></pre>

- **Locking**: Composer resuelve las versiones y las fija en `composer.lock`. Se instalan 2 paquetes: Monolog y su dependencia `psr/log`.
- **Installing ... from lock file**: descarga en `vendor/` exactamente lo que dice el lock.
- **package suggestions**: paquetes opcionales que amplían Monolog (`composer suggest` los lista). No se instalan.
- **No security vulnerability advisories found**: Composer audita automáticamente lo instalado (equivale a `composer audit`).
- **Using version ^3.12**: igual que npm, guarda el rango con circunflejo (`>=3.12 <4.0`).

### 6. Instalar una dependencia de desarrollo: PHPUnit

PHPUnit es el framework de pruebas unitarias de PHP; con `--dev` se guarda en `require-dev`. El primer intento falla:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ composer require --dev phpunit/phpunit</span>
<span style="color:#dcdcaa">Cannot use phpunit/phpunit's latest version 13.4.6 as it requires php &gt;=8.4.1 which is not satisfied by your platform.</span>
Package "<span style="color:#6a9955">phpunit/phpunit</span>" does not exist but is provided by 1 packages. Which version constraint would you like to use? [<span style="color:#6a9955">*</span>]
...
<span style="color:#f48771">Installation failed, reverting ./composer.json and ./composer.lock to their original content.</span>
<span style="color:#89d185">$ composer require --dev phpunit/phpunit:^11</span>
<span style="color:#6a9955">./composer.json has been updated
Running composer update phpunit/phpunit
Loading composer repositories with package information
Updating dependencies</span>
<span style="color:#f48771">Your requirements could not be resolved to an installable set of packages.</span>

  Problem 1
    - phpunit/phpunit[11.0.0, ..., 11.5.57] require ext-dom * -&gt; it is missing from your system. Install or enable PHP's dom extension.
    - Root composer.json requires phpunit/phpunit ^11 -&gt; satisfiable by phpunit/phpunit[11.0.0, ..., 11.5.57].

To enable extensions, verify that they are enabled in your .ini files:
    - /etc/php/8.3/cli/php.ini
    - /etc/php/8.3/cli/conf.d/10-opcache.ini
    - /etc/php/8.3/cli/conf.d/10-pdo.ini
    ...
    - /etc/php/8.3/cli/conf.d/20-mbstring.ini
    ...
You can also run `php --ini` in a terminal to see which files are used by PHP in CLI mode.
Alternatively, you can run Composer with `--ignore-platform-req=ext-dom` to temporarily ignore these required extensions.

<span style="color:#f48771">Installation failed, reverting ./composer.json and ./composer.lock to their original content.</span></pre>

Hay **dos problemas** distintos:

1. **Versión de PHP**: la última PHPUnit (13.4.6) exige PHP 8.4.1 o superior, y la plataforma declarada es 8.2.0 (el PHP real, 8.3, tampoco valdría). PHPUnit 11 es la última rama compatible con PHP 8.2.
2. **Extensión de PHP**: PHPUnit necesita la extensión `dom` (para trabajar con XML), que no está instalada. PHPUnit no es una extensión: es un paquete que **requiere** una extensión de PHP. En Debian/Ubuntu/Mint, `dom` se instala con el paquete `php-xml`. `php-mbstring` también lo pide PHPUnit, aunque aquí ya estaba activo (aparece `20-mbstring.ini` en la lista).

Cuando la instalación falla, Composer deja `composer.json` y `composer.lock` como estaban, así que no queda nada a medias. Instalamos las extensiones y repetimos:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ sudo apt install php-xml php-mbstring</span>
[sudo] contraseña para user:
...
<span style="color:#89d185">$ composer require --dev phpunit/phpunit</span>
...
  - Installing <span style="color:#6a9955">sebastian/diff</span> (<span style="color:#dcdcaa">6.0.2</span>): Extracting archive
  - Installing <span style="color:#6a9955">sebastian/comparator</span> (<span style="color:#dcdcaa">6.3.3</span>): Extracting archive
  ...
  - Installing <span style="color:#6a9955">phpunit/php-code-coverage</span> (<span style="color:#dcdcaa">11.0.12</span>): Extracting archive
  - Installing <span style="color:#6a9955">myclabs/deep-copy</span> (<span style="color:#dcdcaa">1.14.0</span>): Extracting archive
  - Installing <span style="color:#6a9955">phpunit/phpunit</span> (<span style="color:#dcdcaa">11.5.57</span>): Extracting archive
<span style="color:#6a9955">4 package suggestions were added by new dependencies, use `composer suggest` to see details.
Generating autoload files
26 packages you are using are looking for funding.
Use the `composer fund` command to find out more!
No security vulnerability advisories found.</span>
Using version <span style="color:#dcdcaa">^11.5</span> for <span style="color:#6a9955">phpunit/phpunit</span></pre>

Sin indicar versión, Composer elige la más reciente compatible con la plataforma (PHP 8.2): la `11.5.57`, y guarda el rango `^11.5`. Fíjate en el tamaño: Monolog trajo 2 paquetes; PHPUnit, unos 26.

El manifiesto queda así:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ cat composer.json</span>
{
    "name": <span style="color:#ce9178">"user/tienda_php"</span>,
    "autoload": {
        "psr-4": {
            "User\\TiendaPhp\\": <span style="color:#ce9178">"src/"</span>
        }
    },
    "authors": [
        {
            "name": <span style="color:#ce9178">"Nombre Apellido"</span>,
            "email": <span style="color:#ce9178">"correo@ejemplo.net"</span>
        }
    ],
    "require": {
        "php": <span style="color:#ce9178">"&gt;=8.2"</span>,
        "ext-pdo": <span style="color:#ce9178">"*"</span>,
        "monolog/monolog": <span style="color:#ce9178">"^3.12"</span>
    },
    "config": {
        "platform": {
            "php": <span style="color:#ce9178">"8.2.0"</span>
        }
    },
    "require-dev": {
        "phpunit/phpunit": <span style="color:#ce9178">"^11.5"</span>
    }
}</pre>

| Propiedad | Significado |
| --- | --- |
| `name` | Nombre del paquete, en formato `vendor/nombre`. |
| `autoload` → `psr-4` | Asocia cada espacio de nombres a una carpeta para cargar las clases automáticamente (paso 7). En JSON la barra invertida se escribe doble: `User\\TiendaPhp\\`. |
| `authors` | Lista de autores, cada uno con `name` y `email`. |
| `require` | Dependencias de producción y requisitos de plataforma (`php`, `ext-*`). |
| `require-dev` | Dependencias de desarrollo. |
| `config` → `platform` | Versiones de plataforma que Composer simula al resolver dependencias. |
| `description`, `type`, `license`, `minimum-stability` | No aparecen porque los dejamos vacíos en `composer init`. |

`composer.lock` cumple la misma función que `package-lock.json`. Sus partes principales son `packages` (dependencias de producción con su versión exacta, el origen `source`/`dist` y un hash) y `packages-dev` (las de desarrollo). También incluye `content-hash`, un hash del `composer.json` que sirve para detectar si el lock está desactualizado, y `platform` y `platform-overrides`, con los requisitos de plataforma y el `8.2.0` simulado.

Dos comandos que conviene no confundir:

- `composer install`: instala exactamente lo que dice `composer.lock` (si no existe, actúa como `update`). Es el que se usa al clonar el proyecto o al desplegar.
- `composer update`: vuelve a resolver los rangos de `composer.json`, instala lo más nuevo que permiten y reescribe el lock.

### 7. Autocarga PSR-4: usar clases de otros ficheros

Sin autocarga, cada fichero que usa una clase necesita un `require 'ruta/Clase.php'`. Composer genera `vendor/autoload.php`: basta con incluirlo una vez y, cuando el código usa una clase, la busca y la carga automáticamente, tanto las de las librerías de `vendor/` como las nuestras.

**PSR-4** es el estándar que define dónde buscar cada clase. Con `"User\\TiendaPhp\\": "src/"`, la clase `User\TiendaPhp\Precio` debe estar en `src/Precio.php`: el nombre del fichero coincide con el de la clase, respetando mayúsculas.

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ mkdir src</span>
<span style="color:#f48771">mkdir: no se puede crear el directorio «src»: El archivo ya existe</span>
<span style="color:#89d185">$ ls</span>
composer.json  composer.lock  <span style="color:#569cd6">src  vendor</span>
<span style="color:#89d185">$ cd src/</span>
<span style="color:#89d185">$ nano Precio.php</span></pre>

`src/` ya existía porque la creó `composer init` al configurar PSR-4. Creamos la clase `Precio`:

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">src/Precio.php
<span style="color:#6a9955">&lt;?php</span>
<span style="color:#569cd6">namespace</span> User\TiendaPhp;

<span style="color:#569cd6">class</span> Precio
{
    <span style="color:#569cd6">public static function</span> conIva(<span style="color:#4ec9b0">float</span> $base, <span style="color:#4ec9b0">float</span> $tipo = 21): <span style="color:#4ec9b0">float</span>
    {
        <span style="color:#569cd6">return</span> round($base * (1 + $tipo / 100), 2);
    }
}</pre>

- `namespace` debe coincidir con el prefijo PSR-4 del `composer.json`.
- `public static`: el método se llama sin crear un objeto (`Precio::conIva(...)`).
- Recibe la base imponible y el tipo de IVA (21 % por defecto) y devuelve el precio con IVA redondeado a 2 decimales.

> **Corrección**: en la práctica se escribió `namespace Daw\Tienda;`. Con este `composer.json`, el autoloader solo busca en `src/` las clases de `User\TiendaPhp\`, así que no encontraría `Daw\Tienda\Precio` (error `Class "..." not found`). Si se prefiere ese nombre, hay que cambiar el mapeo a `"Daw\\Tienda\\": "src/"` y ejecutar `composer dump-autoload` para regenerar el autoloader.

Después creamos el punto de entrada, `index.php`, **en la raíz del proyecto** (junto a `vendor/`, no dentro de `src/`):

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">index.php
<span style="color:#6a9955">&lt;?php</span>
<span style="color:#569cd6">require</span> __DIR__ . <span style="color:#ce9178">'/vendor/autoload.php'</span>;

<span style="color:#569cd6">use</span> User\TiendaPhp\Precio;

<span style="color:#569cd6">echo</span> Precio::conIva(100), PHP_EOL;</pre>

- `require __DIR__ . '/vendor/autoload.php'`: carga el autoloader. `__DIR__` es la carpeta del propio fichero.
- `use User\TiendaPhp\Precio`: importa la clase para poder escribir `Precio` en lugar del nombre completo. No carga nada todavía; la carga la hace el autoloader la primera vez que se usa la clase.
- `PHP_EOL`: salto de línea.

> **Correcciones** respecto a la práctica:
> - El fichero se guardó como `index.html`. Debe ser `index.php`: un servidor web solo pasa al intérprete de PHP los ficheros `.php`.
> - Se creó dentro de `src/`. Desde ahí, `__DIR__ . '/vendor/autoload.php'` buscaría `src/vendor/autoload.php`, que no existe. Va en la raíz del proyecto (o, si se deja en `src/`, la ruta debe ser `__DIR__ . '/../vendor/autoload.php'`).
> - Se escribió `use User\Tienda\Precio;`. El espacio de nombres correcto es `User\TiendaPhp`.

Al ejecutarlo desde la raíz del proyecto, debe mostrar el precio con IVA (100 + 21 %):

<pre style="display:block;background:#111214;border:1px solid #44474d;color:#d4d4d4;padding:0.55em 0.75em;margin:0.6em 0;border-radius:4px;overflow-x:auto;white-space:pre-wrap">
<span style="color:#89d185">$ cd ..</span>
<span style="color:#89d185">$ php index.php</span>
121</pre>

Con PSR-4, las clases nuevas que se añadan a `src/` se encuentran sin hacer nada más; `composer dump-autoload` solo hace falta si se cambia la sección `autoload` del `composer.json`.

---

## Parte 3: ¿Se deben borrar las dependencias de desarrollo al desplegar?

**Sí: en producción no deben estar las dependencias de desarrollo**, pero no se borran a mano. Se le pide al gestor que instale, a partir del fichero de bloqueo, solo las de producción. Tampoco se elimina la sección `devDependencies`/`require-dev` del manifiesto: se sigue necesitando para desarrollar.

Motivos:

- **Tamaño y tiempo de despliegue**: en esta práctica, ESLint añadió 75 paquetes frente a los 65 de Express, y PHPUnit unos 26 frente a los 2 de Monolog.
- **Seguridad**: menos código instalado supone menos superficie de ataque. Las 3 vulnerabilidades que detectó `npm audit` venían de ESLint y no tienen por qué llegar al servidor. Un caso real: una versión antigua de PHPUnit incluía un script (`eval-stdin.php`, CVE-2017-9841) que permitía ejecutar código en servidores que publicaban la carpeta `vendor/` en la web.
- **Rendimiento**: en PHP, además, se puede optimizar el autoloader para producción.

Comandos para instalar solo lo de producción:

```bash
# npm
npm ci --omit=dev

# Composer
composer install --no-dev --optimize-autoloader
```

- `npm ci`: instalación limpia y exacta desde `package-lock.json`.
- `--omit=dev`: no instala las `devDependencies` (en npm 6 o anterior era `--production`). Si la variable de entorno `NODE_ENV` vale `production`, npm las omite por defecto. Si ya estaban instaladas, `npm prune --omit=dev` las elimina de `node_modules`.
- `composer install`: instala exactamente lo que dice `composer.lock`.
- `--no-dev`: no instala el bloque `require-dev` (y lo elimina si ya estaba instalado).
- `--optimize-autoloader` (`-o`): genera un mapa de todas las clases para que la autocarga sea más rápida.

**Excepción**: si para construir la aplicación hacen falta herramientas de desarrollo (compilar TypeScript, empaquetar con Vite o webpack, pasar los tests), se instala todo en la fase de construcción (por ejemplo, en el pipeline de integración continua), se ejecutan los tests y el *build*, y al servidor solo se lleva el resultado junto con las dependencias de producción. Nunca se despliega copiando el `node_modules/` o el `vendor/` del equipo de desarrollo.

### Resumen de comandos

| Acción | npm | Composer |
| --- | --- | --- |
| Crear el manifiesto | `npm init -y` | `composer init` |
| Añadir dependencia | `npm install paquete` | `composer require vendor/paquete` |
| Añadir dependencia de desarrollo | `npm install -D paquete` | `composer require --dev vendor/paquete` |
| Instalar exactamente desde el lock | `npm ci` | `composer install` |
| Actualizar dentro de los rangos | `npm update` | `composer update` |
| Ver paquetes desactualizados | `npm outdated` | `composer outdated` |
| Auditoría de seguridad | `npm audit` | `composer audit` |
| Árbol de dependencias | `npm ls` | `composer show --tree` |
| Instalar para producción | `npm ci --omit=dev` | `composer install --no-dev -o` |
| Manifiesto / bloqueo | `package.json` / `package-lock.json` | `composer.json` / `composer.lock` |
| Carpeta de dependencias | `node_modules/` | `vendor/` |
