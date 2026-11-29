# Práctica 2 — Git, documentación e integración continua

| **Alumno** | Alejandro Martínez Corral |
|---|---|
| **Módulo** | Despliegue de Aplicaciones Web |
| **Unidad** | UD2 Despliegue en el entorno de desarrollo |
| **Repositorio** | [github.com/Alexuki/mi_repo](https://github.com/Alexuki/mi_repo) |

---

## Paso 1. Crear el repositorio y el proyecto mínimo

> Crear un repositorio con un proyecto mínimo en JavaScript o PHP: dos o tres funciones con sentido, por ejemplo un cálculo de precios con impuestos.

### Respuesta

Se crea el repositorio local con `git init -b main`. La opción `-b` da nombre a la rama inicial; sin ella, Git la llamaría `master`.

![Paso 1.1: repositorio local en la rama main](imagenes/01_01.png)

El proyecto es una pequeña librería de cálculo de precios en JavaScript:

- `src/precios.js`: tres funciones, `redondear`, `calcularSubtotal` y `aplicarDescuento`.
- `src/index.js`: ejemplo de uso.

Los impuestos se dejan para la rama `feature/impuestos` del paso 4.

![Paso 1.2: ejecución del ejemplo de uso](imagenes/01_03.png)

Con `git add src/` se pasan los ficheros al área de preparación (lo que entrará en el siguiente commit) y con `git commit` se guardan en el historial.

![Paso 1.3: primer commit en main](imagenes/01_04.png)

Se crea en GitHub un repositorio público y vacío (sin README, `.gitignore` ni licencia), para que no tenga commits que no estén en el repositorio local.

Se conecta el repositorio local con el remoto y se sube la rama `main`:

- `git remote add origin <url>`: guarda la URL de GitHub con el nombre `origin`.
- `git push -u origin main`: sube `main` a `origin`. La opción `-u` deja la rama local enlazada con `origin/main`, así los siguientes `git push` y `git pull` no necesitan indicar a dónde.

![Paso 1.4: conexión con el remoto y primer push](imagenes/01_07.png)

![Paso 1.5: el repositorio en GitHub con el primer commit](imagenes/01_08.png)

---

## Paso 2. `.gitignore` y `README.md`

> Añadir un `.gitignore` adecuado y un `README.md` con descripción, requisitos, instalación y uso.

### Respuesta

El `.gitignore` solo incluye lo que genera este proyecto: `node_modules/` (dependencias, se reinstalan con `npm install`), `docs/api/` (documentación generada por JSDoc) y `.env` (variables de entorno con claves). `package-lock.json` no se ignora: se versiona junto a `package.json`.

Se comprueba con `git check-ignore -v`, que recibe una o varias rutas e indica cuáles ignoraría Git y por qué regla, con el formato `fichero:línea:patrón` seguido de la ruta. Por ejemplo, `.gitignore:2:node_modules/  node_modules/express` significa que esa ruta se ignora por la línea 2. Las rutas que no aparecen, como `src/precios.js`, no se ignoran. Funciona aunque las rutas aún no existan, así que sirve para probar el `.gitignore` antes de instalar nada.

![Paso 2.1: .gitignore y comprobación de las rutas ignoradas](imagenes/02_01.png)

El `README.md` recoge la descripción, los requisitos (Node.js 22 o superior), la instalación y un ejemplo de uso con su resultado. El README se irá actualizando a medida que avance el proyecto; por ejemplo, la instalación con `npm install` y `npm start` se añade cuando existe el `package.json` (paso 3).

Tras el commit del README se suben los cambios con `git push`. Ya no hace falta indicar `origin main`: gracias al `-u` del paso 1, la rama `main` sabe a qué rama remota corresponde. El push sube de una vez todos los commits pendientes, en este caso el del `.gitignore` y el del README.

![Paso 2.2: commit del README y push de los dos commits](imagenes/02_03.png)

---

## Paso 3. Gestor de paquetes y dependencia de desarrollo

> Configurar el gestor de paquetes (npm o Composer), instalar una dependencia de desarrollo y comprobar qué ficheros se versionan y cuáles no.

### Respuesta

Se usa npm, el gestor de paquetes de Node.js. `npm init` crea el `package.json`, el **manifiesto** del proyecto: nombre, versión, descripción, scripts y dependencias. Con `-y` acepta los valores por defecto sin hacer preguntas; npm toma la descripción del README y la URL del repositorio del remoto de Git.

![Paso 3.1: creación del package.json con npm init](imagenes/03_01.png)

Se ajustan algunos campos generados: `"type": "module"` para poder usar `import`/`export` (npm pone `"commonjs"` por defecto y el código fallaba), `main` apunta a `src/precios.js`, se añade el autor y un script `start` para ejecutar el ejemplo con `npm start`.

```json
"main": "src/precios.js",
"scripts": {
  "start": "node src/index.js"
},
"author": "Alejandro Martínez Corral",
"type": "module",
```

![Paso 3.2: ejecución del ejemplo con npm start](imagenes/03_03.png)

Se instala ESLint, el linter que usará el pipeline del paso 8, como dependencia de desarrollo con `npm install --save-dev eslint`. La opción `--save-dev` la anota en `devDependencies`: hace falta para desarrollar y comprobar el código, pero no para que la librería funcione. npm descarga ESLint y sus dependencias en `node_modules/` y crea `package-lock.json`.

![Paso 3.3: instalación de ESLint como dependencia de desarrollo](imagenes/03_04.png)

```json
"devDependencies": {
  "eslint": "^10.15.0"
}
```

Se comprueba qué se versiona: `node_modules/` existe en la carpeta, pero `git status` no lo muestra porque está en el `.gitignore` (ocupa 16 MB y se regenera con `npm install`). En cambio, `package.json` y `package-lock.json` sí aparecen para versionarse.

![Paso 3.4: node_modules existe pero Git lo ignora](imagenes/03_06.png)

`package.json` y `package-lock.json` se confirman juntos, porque los dos describen las mismas dependencias, y se suben a GitHub.

---

## Paso 4. Ramas y solicitud de incorporación

> Trabajar con ramas: crear `feature/impuestos`, hacer al menos tres confirmaciones con mensajes correctos, y abrir una solicitud de incorporación hacia `main`.

### Respuesta

Se crea la rama `feature/impuestos` con `git switch -c`, que crea la rama y cambia a ella. La rama parte del último commit de `main`, y en ella se desarrolla el cálculo de impuestos sin tocar `main`.

![Paso 4.1: creación de la rama feature/impuestos](imagenes/04_01.png)

Los commits de la rama siguen la convención *Conventional Commits* (`tipo: resumen`): el tipo indica la clase de cambio (`feat` para funcionalidad nueva, `docs` para documentación…) y el resumen dice qué hace el commit, en imperativo.

El primer commit añade `calcularImpuesto(precio, porcentaje = 21)`, que devuelve el importe del impuesto; si no se indica porcentaje, usa el 21 % del IVA general. Antes de confirmar, `git diff` muestra las líneas añadidas (en verde, con `+`).

![Paso 4.2: git diff y primer commit de la rama](imagenes/04_02.png)

El segundo commit añade `aplicarImpuesto`, que devuelve el precio con el impuesto incluido reutilizando `calcularImpuesto`. El tercero actualiza el ejemplo (`src/index.js`) y el README con el cálculo de impuestos.

`git log --oneline --graph --all` muestra el historial de todas las ramas: `feature/impuestos` va tres commits por delante de `main`. El gráfico es una línea recta porque `main` no ha cambiado desde que se creó la rama.

![Paso 4.3: los tres commits de feature/impuestos por delante de main](imagenes/04_03.png)

La rama se sube con `git push -u origin feature/impuestos`; como es nueva, el `-u` la enlaza con su copia remota. GitHub responde con el enlace para crear la solicitud de incorporación.

![Paso 4.4: subida de la rama a GitHub](imagenes/04_04.png)

En GitHub se abre la solicitud de incorporación (*pull request*) de `feature/impuestos` hacia `main`. Una pull request propone integrar los cambios de una rama en otra y permite revisarlos antes de fusionarlos; GitHub comprueba además si se pueden fusionar sin conflictos (*Able to merge*).

![Paso 4.5: pull request abierta con los tres commits de la rama](imagenes/04_07.png)

La pull request se fusiona con la opción por defecto, *Create a merge commit*, que conserva los tres commits de la rama y añade un commit de fusión en `main`.

En local se cambia a `main` y se descarga la fusión con `git pull`. El historial muestra ahora cómo la rama se separa de `main` y vuelve a unirse en el commit de fusión.

![Paso 4.6: main actualizado y historial con la rama fusionada](imagenes/04_09.png)

---

## Paso 5. Conflicto provocado

> Provocar un conflicto a propósito modificando la misma línea en dos ramas, resolverlo y documentar cómo.

### Respuesta

Se modifica de dos formas distintas la misma línea de `src/precios.js` (el mensaje de error de `aplicarDescuento`): primero en `feature/impuestos` y después en `main`.

Los commits se hacen con `git commit -am`: la opción `-a` añade automáticamente todos los ficheros ya versionados que se han modificado o borrado, sin necesidad de `git add`; los ficheros nuevos no se incluyen.

![Paso 5.1: cambio de la línea en feature/impuestos y commit](imagenes/05_00.png)

Tras los dos commits, las ramas han divergido: cada una tiene un commit que la otra no tiene.

![Paso 5.2: main y feature/impuestos con un commit distinto sobre la misma línea](imagenes/05_01.png)

Al fusionar `feature/impuestos` en `main` con `git merge`, Git no puede decidir qué versión de la línea conservar y detiene la fusión con un conflicto. `git status` muestra el fichero en «Rutas no fusionadas» (modificado por ambos).

![Paso 5.3: conflicto al fusionar feature/impuestos en main](imagenes/05_02.png)

En el fichero, Git marca las dos versiones: entre `<<<<<<< HEAD` y `=======` está la de la rama actual (`main`), y entre `=======` y `>>>>>>> feature/impuestos`, la de la rama que se fusiona.

![Paso 5.4: marcas de conflicto en src/precios.js](imagenes/05_03.png)

Para resolverlo hay que dejar la versión final de la línea y borrar las marcas. VS Code ofrece botones para quedarse con una de las versiones (*Accept Current Change*, *Accept Incoming Change*) o con las dos (*Accept Both Changes*), pero también se puede escribir a mano una solución distinta. Aquí se combinan las dos: «El porcentaje de descuento» de `feature/impuestos` y «no puede ser menor que 0 ni mayor que 100» de `main`.

![Paso 5.5: línea resuelta combinando las dos versiones](imagenes/05_04.png)

Después, `git add` marca el conflicto como resuelto y `git commit --no-edit` crea el commit de fusión con el mensaje que propone Git, sin abrir el editor.

![Paso 5.6: fin de la fusión e historial con las dos ramas unidas](imagenes/05_05.png)

Por último, se suben a GitHub `main` y `feature/impuestos`, que tenía un commit nuevo.

---

## Paso 6. Documentación de las funciones

> Documentar las funciones con JSDoc o phpDocumentor y generar el sitio de documentación en `docs/api`.

### Respuesta

Se completan los comentarios JSDoc de `src/precios.js`: tipos de parámetros y valores devueltos (`{number}`), errores que lanza cada función (`@throws {RangeError}`), un ejemplo de uso (`@example`) y un comentario de módulo (`@module precios`) que agrupa todas las funciones en una misma página.

```js
/**
 * Aplica un descuento a un precio.
 * @param {number} precio Precio original.
 * @param {number} porcentaje Porcentaje de descuento (0-100).
 * @returns {number} El precio con el descuento aplicado.
 * @throws {RangeError} Si el porcentaje no está entre 0 y 100.
 * @example
 * aplicarDescuento(59.97, 10); // 53.97
 */
```

JSDoc se instala como dependencia de desarrollo (`npm install --save-dev jsdoc`), porque solo hace falta para generar la documentación, y en `package.json` se añade el script `docs`. Los *scripts* de `package.json` son tareas con nombre: `npm start` y `npm test` se ejecutan directamente y el resto con `npm run <nombre>`, en este caso `npm run docs`. npm encuentra los programas instalados en `node_modules`, así que no hace falta instalar JSDoc de forma global.

El script ejecuta `jsdoc src -d docs/api -R README.md`: documenta los ficheros de `src`, deja la web generada en `docs/api` (`-d`, destino) y usa el README como portada (`-R`).

![Paso 6.1: generación de la documentación con npm run docs](imagenes/06_04.png)

La documentación es una web estática que se abre directamente en el navegador. La portada muestra el README y la página del módulo `precios` muestra cada función con sus parámetros, el error que lanza, el valor que devuelve y el ejemplo.

![Paso 6.2: página del módulo precios con la documentación de aplicarDescuento](imagenes/06_06.png)

`docs/api` no se versiona (está en el `.gitignore`), porque se genera a partir del código; solo se confirman los cambios de `package.json` y `package-lock.json`.

---

## Paso 7. Protección de la rama principal y seguridad

> Configurar la protección de la rama principal y describir las medidas de seguridad aplicadas al repositorio: autenticación, permisos, secretos y copias.

### Respuesta

La rama `main` se protege con un *ruleset* de GitHub (*Settings → Rules → Rulesets*): un conjunto de reglas que GitHub aplica a las ramas indicadas y que impide los cambios que no las cumplen. El ruleset `proteger_rama_main` está activo, se aplica a la rama por defecto (`main`) y no tiene excepciones (*bypass list* vacía), así que también afecta al propietario del repositorio.

Reglas activadas:

- **Restrict deletions**: nadie puede borrar `main`.
- **Block force pushes**: nadie puede reescribir el historial de `main` con `git push --force`.
- **Require a pull request before merging**: los cambios solo pueden llegar a `main` mediante una pull request; un `git push` directo se rechaza. Se exigen 0 aprobaciones porque el proyecto tiene un único desarrollador y GitHub no permite aprobar la propia pull request.

*Require status checks to pass*, que exige que el pipeline termine correctamente antes de fusionar, se activará en el paso 8, cuando exista el pipeline.

![Paso 7.1: reglas disponibles; restringir borrados y bloquear force push](imagenes/07_02.png)

![Paso 7.2: pull request obligatoria con 0 aprobaciones](imagenes/07_03.png)

Para comprobar la protección se intenta subir directamente a `main` un commit vacío (`git commit --allow-empty`, que permite confirmar sin cambios). GitHub lo rechaza (`GH013: Repository rule violations`, «Changes must be made through a pull request»). Después se descarta ese commit local con `git reset --hard origin/main`, que devuelve la rama y los ficheros al commit de GitHub.

![Paso 7.3: push directo a main rechazado por el ruleset](imagenes/07_04.png)

#### Medidas de seguridad del repositorio

**Autenticación.** El acceso a la cuenta de GitHub tiene contraseña y verificación en dos pasos (2FA) con una aplicación de autenticación: además de la contraseña, se pide un código temporal del móvil, así que robar la contraseña no basta para entrar. Las operaciones de Git (`push`, `pull`) se autentican por HTTPS con el inicio de sesión de GitHub en VS Code, que usa un token en lugar de la contraseña, y los commits usan el correo *noreply* para no publicar el correo real.

![Paso 7.4: verificación en dos pasos activada con aplicación de autenticación](imagenes/07_09_2fa.png)

**Permisos.** El repositorio es público: cualquiera puede verlo y clonarlo, pero no tiene colaboradores, así que solo el propietario puede escribir en él. Otras personas solo podrían proponer cambios mediante un *fork* y una pull request. Además, el ruleset impide borrar `main` o reescribir su historial, también al propietario.

![Paso 7.5: repositorio público sin colaboradores](imagenes/07_06.png)

**Secretos.** El fichero `.env`, donde irían las claves, está en el `.gitignore`. En GitHub están activadas *Secret Protection*, que revisa el repositorio en busca de claves expuestas, y *Push protection*, que bloquea un push que contenga claves conocidas (tokens, claves de API…). Si el pipeline necesitara claves, se guardarían en *Settings → Secrets and variables → Actions*, nunca en el código.

![Paso 7.6: Secret Protection y Push protection activadas](imagenes/07_08.png)

**Dependencias.** *Dependabot*, que avisaría si alguna dependencia tiene una vulnerabilidad conocida (la versión automática de `npm audit`), no se ha activado.

**Copias.** Git es distribuido: cada clon tiene el historial completo. El repositorio existe en el equipo local y en GitHub, y al terminar la práctica se guarda otra copia del proyecto en el repositorio de la asignatura. Para una copia de seguridad completa de un repositorio (todas las ramas y etiquetas) se puede usar `git clone --mirror`.

---

## Paso 8. Flujo de GitHub Actions

> Crear un flujo de GitHub Actions que, en cada envío y en cada solicitud de incorporación, instale dependencias, pase el linter, ejecute las pruebas y genere la documentación como artefacto.

### Respuesta

Como `main` está protegida, el pipeline se prepara en una rama nueva, `ci/pipeline`, que llegará a `main` mediante una pull request.

Para el linter se instalan dos dependencias de desarrollo más: `@eslint/js`, con las reglas recomendadas de ESLint, y `globals`, una lista de las variables globales de cada entorno. Con ella se indica a ESLint que el código se ejecuta en Node.js, donde existen variables como `console` o `process`; si no, las marcaría como no definidas.

![Paso 8.1: rama ci/pipeline e instalación de @eslint/js y globals](imagenes/08_01.png)

La configuración de ESLint está en `eslint.config.js`. El fichero exporta con `export default` una lista de objetos de configuración, que ESLint lee al arrancar: carpetas que se ignoran (`docs/` y `node_modules/`), las reglas recomendadas y las opciones del lenguaje (JavaScript moderno con módulos y variables globales de Node).

En `package.json` se añade el script `lint`, que ejecuta `eslint .` sobre todo el proyecto.

```js
import js from '@eslint/js';
import globals from 'globals';

export default [
  { ignores: ['docs/', 'node_modules/'] },
  js.configs.recommended,
  {
    languageOptions: {
      ecmaVersion: 'latest',
      sourceType: 'module',
      globals: { ...globals.node },
    },
  },
];
```

`npm run lint` no muestra ningún aviso, así que el código cumple las reglas. `echo $?` muestra el código de salida del último comando: `0` significa que ha terminado bien; si ESLint encontrara errores, devolvería `1`. Ese código es lo que usa el pipeline para saber si un paso ha fallado.

![Paso 8.2: ESLint sin errores y código de salida 0](imagenes/08_05.png)

Las pruebas se escriben en `tests/precios.test.js` con `node:test`, el ejecutor de pruebas que incluye Node, así que no hace falta instalar nada. Cada `test` comprueba un caso: `assert.equal` que una función devuelve el valor esperado y `assert.throws` que lanza un `RangeError` con datos no válidos.

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { aplicarDescuento /* … y el resto de funciones */ } from '../src/precios.js';

test('aplicarDescuento resta el porcentaje', () => {
  assert.equal(aplicarDescuento(59.97, 10), 53.97);
});

test('aplicarDescuento rechaza porcentajes fuera de 0-100', () => {
  assert.throws(() => aplicarDescuento(100, 150), RangeError);
});
```

El fichero completo tiene 7 pruebas, una o dos por función (ver el repositorio).

El script `test` pasa a ser `node --test`, que busca por sí solo los ficheros `*.test.js` y los ejecuta.

Los scripts de `package.json` quedan así:

```json
"scripts": {
  "start": "node src/index.js",
  "test": "node --test",
  "docs": "jsdoc src -d docs/api -R README.md",
  "lint": "eslint ."
}
```

`npm test` ejecuta las 7 pruebas y todas pasan (`pass 7`, `fail 0`). Si alguna fallara, el comando terminaría con código 1, igual que el linter.

![Paso 8.3: las 7 pruebas pasan](imagenes/08_08.png)

El flujo se define en `.github/workflows/ci.yml`, en la raíz del repositorio, que es donde GitHub busca los flujos.

El flujo se ejecuta en cada push a `main` y en cada pull request, en una máquina Ubuntu que proporciona GitHub (*runner*). Sus pasos son: descargar el código, instalar Node 24, instalar las dependencias, pasar el linter, ejecutar las pruebas, generar la documentación y subirla como artefacto. Los pasos con `uses` son acciones ya hechas que se reutilizan; los que llevan `run` son comandos, los mismos que se ejecutan en local. Las dependencias se instalan con `npm ci`, que instala exactamente lo que indica `package-lock.json`, parte de cero y falla si no coincide con `package.json`; así cada ejecución es reproducible. Si un paso falla (código de salida distinto de 0), los siguientes no se ejecutan.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  verificar:
    runs-on: ubuntu-latest
    steps:
      - name: Descargar el código
        uses: actions/checkout@v7
      - name: Instalar Node.js
        uses: actions/setup-node@v7
        with:
          node-version: '24'
          cache: 'npm'
      - name: Instalar dependencias
        run: npm ci
      - name: Pasar el linter
        run: npm run lint
      - name: Ejecutar las pruebas
        run: npm test
      - name: Generar la documentación
        run: npm run docs
      - name: Subir la documentación como artefacto
        uses: actions/upload-artifact@v7
        with:
          name: documentacion
          path: docs/api
```

Al abrir la pull request de `ci/pipeline` hacia `main`, GitHub lanza el pipeline y muestra su estado en la propia pull request (*CI / verificar*).

El pipeline termina en verde en 12 segundos. En el registro de cada paso se ve la misma salida que en local: ESLint sin avisos, las 7 pruebas superadas y la documentación generada.

![Paso 8.4: todos los pasos del job verificar completados](imagenes/08_14.png)

En el resumen de la ejecución aparece el artefacto `documentacion`: la web generada por JSDoc, guardada por el pipeline. La máquina de GitHub se borra al terminar, así que lo que se quiera conservar se sube como artefacto. Se descarga como `.zip` y contiene la misma web que se genera en local.

![Paso 8.5: artefacto documentacion en el resumen de la ejecución](imagenes/08_16.png)

Una vez que el pipeline se ha ejecutado, se exige en el ruleset de `main` (*Require status checks to pass*, con el check `verificar`). Desde ese momento, una pull request no se puede fusionar si el pipeline no termina en verde. En la pull request, el check aparece marcado como *Required*.

![Paso 8.6: el job verificar como comprobación obligatoria en el ruleset](imagenes/08_20.png)

![Paso 8.7: pipeline en verde y marcado como Required en la pull request](imagenes/08_22.png)

Se fusiona la pull request, y la fusión cuenta como un push a `main`, así que el pipeline vuelve a ejecutarse. La pestaña *Actions* muestra las dos ejecuciones del flujo CI, ambas en verde: la #1, lanzada al abrir la pull request sobre la rama `ci/pipeline`, y la #2, lanzada por el push a `main` al fusionar.

![Paso 8.8: las dos ejecuciones del pipeline en la pestaña Actions](imagenes/08_24.png)

Por último se actualiza `main` en local con `git pull`. El historial muestra la rama `ci/pipeline` con sus tres commits integrada en `main` con un commit de fusión.

![Paso 8.9: main actualizado e historial con la rama ci/pipeline fusionada](imagenes/08_25.png)

---

## Paso 9. Pipeline en rojo y en verde

> Romper el código a propósito, comprobar que el pipeline falla, leer el registro de error, corregirlo y verificar que vuelve a pasar.

### Respuesta

En una rama nueva, `test/pipeline-rojo`, se introduce un error de lógica en `aplicarDescuento`: se cambia `1 - porcentaje / 100` por `1 + porcentaje / 100`, de modo que la función suma el descuento en lugar de restarlo.

```js
return redondear(precio * (1 + porcentaje / 100));   // antes: (1 - porcentaje / 100)
```

El linter no detecta nada, porque el código es válido; solo hace algo distinto de lo esperado. Se confirma el cambio y se sube la rama.

![Paso 9.1: el linter pasa; commit y subida de la rama](imagenes/09_02.png)

Al abrir la pull request, el pipeline falla: *All checks have failed*, con `CI / verificar` en rojo y marcado como *Required*. Por la regla del ruleset, el botón *Merge pull request* queda desactivado: el código roto no puede llegar a `main`.

![Paso 9.2: pipeline en rojo y fusión bloqueada en la pull request](imagenes/09_03.png)

En la lista de pasos se ve dónde se ha parado: hasta el linter todo está en verde, falla «Ejecutar las pruebas» (✖) y los pasos siguientes no se ejecutan (⊘). Por eso no se genera la documentación ni el artefacto.

![Paso 9.3: el job se detiene en el paso de las pruebas](imagenes/09_04.png)

**Interpretación del registro:**

- Resumen: `tests 7`, `pass 6`, `fail 1`. Falla una sola prueba, «aplicarDescuento resta el porcentaje», definida en `tests/precios.test.js` (línea 24).
- `AssertionError: Expected values to be strictly equal: 65.97 !== 53.97`: la función ha devuelto **65.97** (`actual`) cuando se esperaba **53.97** (`expected`).
- 53.97 es 59.97 con un 10 % de descuento; 65.97 es 59.97 **más** un 10 % (59.97 × 1,10). Es decir, la función está sumando el porcentaje en vez de restarlo, lo que lleva directamente al signo cambiado de la fórmula.
- Las demás pruebas pasan, incluida la de `aplicarImpuesto`, así que el error está aislado en `aplicarDescuento`.
- `Error: Process completed with exit code 1`: `npm test` terminó con código 1, y GitHub Actions marca el paso como fallido y detiene el pipeline.

![Paso 9.4: registro del paso de pruebas con el error](imagenes/09_05.png)

Se corrige el signo de la fórmula y, antes de subirlo, se comprueba en local que las 7 pruebas pasan. El commit se sube a la misma rama, así que la pull request se actualiza y el pipeline se vuelve a ejecutar.

```js
return redondear(precio * (1 - porcentaje / 100));   // signo corregido
```

![Paso 9.5: pruebas en verde en local, commit y subida de la corrección](imagenes/09_07.png)

En la pull request cada commit muestra el resultado de su ejecución: el que rompe el código, con ✗, y la corrección, con ✓. El pipeline vuelve a pasar (*All checks have passed*) y el botón de fusión se activa.

![Paso 9.6: pipeline de nuevo en verde y fusión permitida](imagenes/09_08.png)

Se fusiona la pull request y se actualiza `main` en local (el resultado se ve en el historial final del paso 10).

---

## Paso 10. Versión `v1.0.0` y `CHANGELOG.md`

> Etiquetar la versión `v1.0.0` y redactar un `CHANGELOG.md` con el formato Keep a Changelog.

### Respuesta

El `CHANGELOG.md` sigue el formato *Keep a Changelog*: las versiones van de la más reciente a la más antigua, cada una con su fecha, y los cambios se agrupan por tipo (*Added*, *Changed*, *Fixed*…). La sección `[Unreleased]` recoge los cambios todavía sin versión. La versión 1.0.0 incluye en *Added* las funciones, la documentación, el linter, las pruebas y el pipeline, y en *Changed* el mensaje de error de `aplicarDescuento`. El error del paso 9 no aparece porque se introdujo y se corrigió antes de publicar la versión.

Como `main` está protegida, el CHANGELOG llega por una rama (`docs/changelog`) y una pull request, que pasa el pipeline antes de fusionarse.

![Paso 10.1: pull request del CHANGELOG con el pipeline en verde](imagenes/10_02.png)

Sobre el último commit de `main` se crea la etiqueta **anotada** `v1.0.0` con `git tag -a`. A diferencia de una etiqueta ligera, que es solo un nombre, una anotada guarda autor, fecha y mensaje, como se ve con `git show`. Las etiquetas no se suben con un `git push` normal: hay que enviarlas con `git push origin v1.0.0`. El ruleset no las afecta, porque solo protege ramas.

![Paso 10.2: creación y subida de la etiqueta anotada v1.0.0](imagenes/10_04.png)

A partir de la etiqueta se publica una *release* en GitHub con las notas de la versión copiadas del CHANGELOG. Así el enlace `[1.0.0]` del CHANGELOG lleva a esta página, que además ofrece el código de esa versión para descargar.

![Paso 10.3: release v1.0.0 con las notas del CHANGELOG](imagenes/10_07.png)

El historial completo del repositorio resume la práctica. Siguiendo el flujo *GitHub Flow*, cada cambio se hizo en una rama corta y se integró en `main`:

- `feature/impuestos`: los tres commits de impuestos y la pull request #1 (paso 4). Después, la fusión en local con el conflicto resuelto (`736ee85`, paso 5).
- `ci/pipeline`: el linter, las pruebas y el flujo de GitHub Actions, en la pull request #2 (paso 8).
- `test/pipeline-rojo`: el código roto y su corrección, en la pull request #3 (paso 9).
- `docs/changelog`: el CHANGELOG, en la pull request #4 (paso 10), con la etiqueta `v1.0.0` sobre su commit de fusión.

![Paso 10.4: historial completo de ramas y commits con la etiqueta v1.0.0](imagenes/10_09.png)

---

## Cuestiones

### 1. ¿Qué diferencia hay entre el manifiesto y el fichero de bloqueo, y por qué ambos se versionan?

El **manifiesto** (`package.json`) declara qué necesita el proyecto y en qué **rango** de versiones. Por ejemplo, `"eslint": "^10.15.0"` admite cualquier 10.x igual o superior, pero no la 11. Lo escribe el equipo.

El **fichero de bloqueo** (`package-lock.json`) lo genera npm y anota la versión **exacta** de cada paquete instalado, también de los indirectos.

Se versionan los dos porque se complementan. El manifiesto dice qué dependencias hay y para qué. El bloqueo garantiza que en cualquier equipo, en el pipeline y en producción se instale exactamente lo mismo. Sin él, una actualización menor de una dependencia indirecta podría romper el proyecto. El pipeline usa `npm ci`, que instala solo lo que dice el bloqueo y falla si no coincide con el manifiesto.

---

### 2. ¿Por qué es mala idea reescribir con rebase el historial de una rama que ya han descargado otras personas?

`git rebase` no mueve los commits: crea **commits nuevos**, con otro identificador, que sustituyen a los originales. Lo mismo pasa con `git commit --amend` o `git reset`.

Si la rama ya está en el remoto y otras personas la han descargado, sus copias tienen los commits antiguos y el remoto los nuevos. Las dos historias ya no coinciden. Para subir la versión reescrita hay que forzar el push (`git push --force`), y el siguiente `pull` de los demás mezcla las dos historias: commits duplicados, conflictos que ya estaban resueltos y, en el peor caso, trabajo ajeno que desaparece del remoto.

Por eso el rebase solo se usa con commits locales que no se han compartido. En una rama compartida se integra con `merge` y se deshace con `git revert`, que añade un commit nuevo sin reescribir nada. En este repositorio, el ruleset de `main` bloquea el *force push*, así que su historial no se puede reescribir.

---

### 3. ¿Qué habría pasado si el fichero con las claves hubiera llegado a confirmarse? Describe los pasos de respuesta.

Las claves quedarían en el historial de Git, y borrar el fichero en el commit siguiente no lo arregla: cualquiera que clone el repositorio puede recuperar el commit anterior.

Pasos de respuesta:

1. **Revocar y cambiar las claves**,
2. **Revisar si se han usado**, en los registros del servicio, por si hubo accesos indebidos.
3. **Limpiar el historial** con herramientas como `git filter-repo` o BFG, y subirlo forzando el push. Para eso hay que desactivar un momento la protección de la rama, y los colaboradores tienen que volver a clonar el repositorio.
4. **Evitar que se repita:** `.env` en el `.gitignore` (como ya está), un `.env.example` sin valores, *Secret Protection* y *Push protection* activadas y, para el pipeline, guardar las claves en *Secrets* de GitHub Actions.

---

### 4. ¿Qué comprueba exactamente tu pipeline y qué otra comprobación añadirías antes de permitir el despliegue?

El pipeline (`CI / verificar`) se ejecuta en cada pull request y en cada push a `main`, en una máquina limpia, y comprueba:

1. **Que las dependencias se instalan de forma reproducible:** `npm ci` falla si `package.json` y `package-lock.json` no coinciden.
2. **Que el código cumple las reglas del linter:** ESLint con las reglas recomendadas detecta errores de sintaxis, variables sin usar o no definidas…
3. **Que las funciones calculan bien:** 7 pruebas unitarias comprueban los resultados de las funciones del código. Detectan errores de lógica que el linter no ve.
4. **Que la documentación se puede generar** con JSDoc, y la guarda como artefacto.

Además, el ruleset exige que esté en verde para fusionar en `main`.

Antes de permitir el despliegue añadiría dos comprobaciones:
- **Auditoría de dependencias** (`npm audit --audit-level=high`), para que falle si alguna dependencia tiene una vulnerabilidad conocida.
- **Cobertura mínima de pruebas.** Con `node --test --experimental-test-coverage` las pruebas cubren el 97 % de `precios.js`, y lo único sin probar es el error de `calcularImpuesto`. Se podría exigir, por ejemplo, un 90 %.

En un proyecto mayor, también un análisis de calidad con puerta de calidad (SonarQube) y un despliegue previo a un entorno de pruebas.

---

### 5. ¿Qué ventaja tiene generar la documentación en el pipeline en lugar de a mano en el equipo de cada uno?

- **Siempre coincide con el código:** se genera a partir del código exacto de cada pull request o de `main`, así que no puede quedarse desactualizada porque alguien olvide regenerarla.
- **Es reproducible:** siempre se genera igual, en una máquina limpia, con la misma versión de JSDoc (la del `package-lock.json`). No depende de lo que cada persona tenga instalado en su equipo.
- **Está disponible para cualquiera:** el artefacto se descarga desde GitHub sin instalar Node ni JSDoc. Se podría ir un paso más allá y publicarla automáticamente como web en GitHub Pages.
- **Hace de comprobación:** si un comentario JSDoc rompe la generación, el pipeline falla y se detecta antes de fusionar.
- **No ensucia el repositorio:** `docs/api` no se versiona (está en el `.gitignore`), porque se puede regenerar en cualquier momento a partir del código.
