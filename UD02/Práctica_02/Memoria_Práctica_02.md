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

Se crea el repositorio local con `git init -b main` (`-b` da nombre a la rama inicial).

![Paso 1.1: repositorio local en la rama main](imagenes/01_01.png)

El proyecto es una pequeña librería de cálculo de precios en JavaScript:

- `src/precios.js`: tres funciones, `redondear`, `calcularSubtotal` y `aplicarDescuento`. Los impuestos se añaden en el paso 4.
- `src/index.js`: ejemplo de uso.

![Paso 1.2: ejecución del ejemplo de uso](imagenes/01_03.png)

Con `git add` se preparan los ficheros y con `git commit` se guardan en el historial.

![Paso 1.3: primer commit en main](imagenes/01_04.png)

Se crea en GitHub un repositorio público y vacío, se conecta con el local (`git remote add origin`) y se sube la rama con `git push -u origin main`. La opción `-u` enlaza las dos ramas, así que los siguientes `git push` no necesitan indicar el destino.

![Paso 1.4: conexión con el remoto y primer push](imagenes/01_07.png)

![Paso 1.5: el repositorio en GitHub con el primer commit](imagenes/01_08.png)

---

## Paso 2. `.gitignore` y `README.md`

> Añadir un `.gitignore` adecuado y un `README.md` con descripción, requisitos, instalación y uso.

### Respuesta

El `.gitignore` excluye `node_modules/` (dependencias), `docs/api/` (documentación generada) y `.env` (claves).

Se comprueba con `git check-ignore -v`, que indica qué regla ignora cada ruta. Por ejemplo, `.gitignore:2:node_modules/  node_modules/express` significa que esa ruta se ignora por la línea 2. Las que no aparecen, como `src/precios.js`, no se ignoran.

![Paso 2.1: .gitignore y comprobación de las rutas ignoradas](imagenes/02_01.png)

El `README.md` recoge la descripción, los requisitos, la instalación y un ejemplo de uso, y se actualiza a medida que avanza el proyecto. Con `git push` se suben los dos commits.

![Paso 2.2: commit del README y push de los dos commits](imagenes/02_03.png)

---

## Paso 3. Gestor de paquetes y dependencia de desarrollo

> Configurar el gestor de paquetes (npm o Composer), instalar una dependencia de desarrollo y comprobar qué ficheros se versionan y cuáles no.

### Respuesta

`npm init -y` crea el `package.json`, el manifiesto del proyecto, con los valores por defecto.

![Paso 3.1: creación del package.json con npm init](imagenes/03_01.png)

Se ajustan algunos campos. El más importante es `"type": "module"`, necesario para usar `import`/`export`, y se añade el script `start`.

```json
"main": "src/precios.js",
"scripts": {
  "start": "node src/index.js"
},
"author": "Alejandro Martínez Corral",
"type": "module",
```

![Paso 3.2: ejecución del ejemplo con npm start](imagenes/03_03.png)

Se instala ESLint con `npm install --save-dev eslint`. La opción `--save-dev` lo anota como dependencia de desarrollo: hace falta para comprobar el código, pero no para que la librería funcione.

![Paso 3.3: instalación de ESLint como dependencia de desarrollo](imagenes/03_04.png)

```json
"devDependencies": {
  "eslint": "^10.15.0"
}
```

Qué se versiona:

| Fichero | ¿Se versiona? | Por qué |
|---|---|---|
| `package.json` | Sí | Declara las dependencias |
| `package-lock.json` | Sí | Fija las versiones exactas |
| `node_modules/` | No | Se regenera con `npm install`. Existe en la carpeta, pero `git status` no lo muestra |

![Paso 3.4: node_modules existe pero Git lo ignora](imagenes/03_06.png)

---

## Paso 4. Ramas y solicitud de incorporación

> Trabajar con ramas: crear `feature/impuestos`, hacer al menos tres confirmaciones con mensajes correctos, y abrir una solicitud de incorporación hacia `main`.

### Respuesta

`git switch -c feature/impuestos` crea la rama y cambia a ella.

![Paso 4.1: creación de la rama feature/impuestos](imagenes/04_01.png)

Los mensajes siguen la convención *Conventional Commits* (`tipo: resumen`), donde el tipo indica la clase de cambio: `feat` para una funcionalidad, `docs` para documentación… Se hacen tres commits:

1. `feat`: función `calcularImpuesto`, que obtiene el importe del IVA.
2. `feat`: función `aplicarImpuesto`, que devuelve el precio con IVA.
3. `docs`: impuestos en el ejemplo y en el README.

Antes de confirmar se revisan los cambios con `git diff`.

![Paso 4.2: git diff y primer commit de la rama](imagenes/04_02.png)

El historial muestra la rama tres commits por delante de `main`. Es una línea recta porque `main` no ha cambiado desde que se creó la rama.

![Paso 4.3: los tres commits de feature/impuestos por delante de main](imagenes/04_03.png)

Se sube la rama y se abre en GitHub la solicitud de incorporación (*pull request*) hacia `main`.

![Paso 4.4: subida de la rama a GitHub](imagenes/04_04.png)

![Paso 4.5: pull request abierta con los tres commits de la rama](imagenes/04_07.png)

Se fusiona con *Create a merge commit* y se actualiza `main` en local con `git pull`. En el historial se ve cómo la rama se separa de `main` y vuelve a unirse en el commit de fusión.

![Paso 4.6: main actualizado y historial con la rama fusionada](imagenes/04_09.png)

---

## Paso 5. Conflicto provocado

> Provocar un conflicto a propósito modificando la misma línea en dos ramas, resolverlo y documentar cómo.

### Respuesta

**1. Provocarlo.** Se modifica la misma línea de `src/precios.js`, el mensaje de error de `aplicarDescuento`, de forma distinta en `feature/impuestos` y en `main`. Con `git commit -am` se confirman los ficheros modificados sin necesidad de `git add`.

![Paso 5.1: cambio de la línea en feature/impuestos y commit](imagenes/05_00.png)

Cada rama tiene ahora un commit que la otra no tiene.

![Paso 5.2: main y feature/impuestos con un commit distinto sobre la misma línea](imagenes/05_01.png)

Al fusionar con `git merge`, Git no puede decidir qué versión conservar y detiene la fusión.

![Paso 5.3: conflicto al fusionar feature/impuestos en main](imagenes/05_02.png)

**2. Identificarlo.** Git marca las dos versiones en el fichero: la de `main` entre `<<<<<<< HEAD` y `=======`, y la de la otra rama entre `=======` y `>>>>>>> feature/impuestos`.

![Paso 5.4: marcas de conflicto en src/precios.js](imagenes/05_03.png)

**3. Resolverlo.** Hay que dejar la versión final y borrar las marcas. Se puede elegir una versión con los botones de VS Code o escribir otra distinta. Aquí se combinan las dos.

![Paso 5.5: línea resuelta combinando las dos versiones](imagenes/05_04.png)

**4. Terminar la fusión.** `git add` marca el conflicto como resuelto y `git commit --no-edit` crea el commit de fusión con el mensaje que propone Git.

![Paso 5.6: fin de la fusión e historial con las dos ramas unidas](imagenes/05_05.png)

---

## Paso 6. Documentación de las funciones

> Documentar las funciones con JSDoc o phpDocumentor y generar el sitio de documentación en `docs/api`.

### Respuesta

Las funciones se documentan con comentarios JSDoc, que indican los parámetros, el valor devuelto, los errores que lanzan y, en su caso, un ejemplo:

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

Se instala JSDoc como dependencia de desarrollo y se añade a `package.json` el script `docs`, que se ejecuta con `npm run docs`. Su comando es `jsdoc src -d docs/api -R README.md`: documenta `src`, deja la web en `docs/api` (`-d`) y usa el README como portada (`-R`).

![Paso 6.1: generación de la documentación con npm run docs](imagenes/06_04.png)

![Paso 6.2: página del módulo precios con la documentación de aplicarDescuento](imagenes/06_06.png)

---

## Paso 7. Protección de la rama principal y seguridad

> Configurar la protección de la rama principal y describir las medidas de seguridad aplicadas al repositorio: autenticación, permisos, secretos y copias.

### Respuesta

#### Protección de `main`

Se crea un *ruleset* en GitHub (*Settings → Rules → Rulesets*), un conjunto de reglas que se aplica a `main` sin excepciones:

- **Restrict deletions:** no se puede borrar la rama.
- **Block force pushes:** no se puede reescribir su historial.
- **Require a pull request before merging:** los cambios solo entran mediante una pull request. Se exigen 0 aprobaciones porque hay un único desarrollador y GitHub no permite aprobar la propia.

![Paso 7.1: reglas disponibles; restringir borrados y bloquear force push](imagenes/07_02.png)

![Paso 7.2: pull request obligatoria con 0 aprobaciones](imagenes/07_03.png)

Para comprobarlo se intenta subir directamente a `main` un commit vacío (`--allow-empty`). GitHub lo rechaza, y se descarta en local con `git reset --hard origin/main`, que deja la rama como en GitHub.

![Paso 7.3: push directo a main rechazado por el ruleset](imagenes/07_04.png)

#### Medidas de seguridad

**Autenticación.** La cuenta tiene contraseña y verificación en dos pasos (2FA) con una aplicación de autenticación. Los commits usan el correo *noreply* de GitHub, para no publicar el real.

![Paso 7.4: verificación en dos pasos activada con aplicación de autenticación](imagenes/07_09_2fa.png)

**Permisos.** El repositorio es público, por lo que cualquiera puede verlo y clonarlo, pero no tiene colaboradores: solo el propietario puede escribir.

![Paso 7.5: repositorio público sin colaboradores](imagenes/07_06.png)

**Secretos.** El fichero `.env` está en el `.gitignore`. Además, están activadas *Secret Protection*, que busca claves expuestas en el repositorio, y *Push protection*, que bloquea los envíos que contienen claves conocidas.

![Paso 7.6: Secret Protection y Push protection activadas](imagenes/07_08.png)

**Copias.** El historial completo está en el equipo local y en GitHub, y hay una copia de los ficheros del proyecto en el repositorio de la asignatura. Para una réplica completa se puede usar `git clone --mirror`.

---

## Paso 8. Flujo de GitHub Actions

> Crear un flujo de GitHub Actions que, en cada envío y en cada solicitud de incorporación, instale dependencias, pase el linter, ejecute las pruebas y genere la documentación como artefacto.

### Respuesta

Como `main` está protegida, se trabaja en una rama nueva, `ci/pipeline`.

#### Linter

Se instalan `@eslint/js`, con las reglas recomendadas, y `globals`, que indica a ESLint qué variables existen en Node (`console`, `process`…).

![Paso 8.1: rama ci/pipeline e instalación de @eslint/js y globals](imagenes/08_01.png)

Configuración, en `eslint.config.js`:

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

`npm run lint` no muestra avisos y su código de salida (`echo $?`) es `0`. Si hubiera errores sería `1`, y así sabe el pipeline que un paso ha fallado.

![Paso 8.2: ESLint sin errores y código de salida 0](imagenes/08_05.png)

#### Pruebas

Se escriben con `node:test`, incluido en Node. Comprueban que las funciones devuelven el valor esperado (`assert.equal`) o que lanzan un error con datos no válidos (`assert.throws`). Dos de las siete:

```js
test('aplicarDescuento resta el porcentaje', () => {
  assert.equal(aplicarDescuento(59.97, 10), 53.97);
});

test('aplicarDescuento rechaza porcentajes fuera de 0-100', () => {
  assert.throws(() => aplicarDescuento(100, 150), RangeError);
});
```

![Paso 8.3: las 7 pruebas pasan](imagenes/08_08.png)

Los scripts de `package.json` quedan así:

```json
"scripts": {
  "start": "node src/index.js",
  "test": "node --test",
  "docs": "jsdoc src -d docs/api -R README.md",
  "lint": "eslint ."
}
```

#### Flujo

Se define en `.github/workflows/ci.yml` y se ejecuta en cada push a `main` y en cada pull request. Los pasos con `uses` son acciones ya hechas y los que llevan `run` son comandos. Se usa `npm ci` porque instala exactamente lo que indica `package-lock.json`. Si un paso falla, los siguientes no se ejecutan.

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

Al abrir la pull request, GitHub ejecuta el flujo y todos los pasos terminan en verde.

![Paso 8.4: todos los pasos del job verificar completados](imagenes/08_14.png)

La documentación queda guardada como artefacto y se puede descargar desde la ejecución.

![Paso 8.5: artefacto documentacion en el resumen de la ejecución](imagenes/08_16.png)

Se añade al ruleset la regla *Require status checks to pass*, para que no se pueda fusionar si el pipeline no está en verde. En la pull request aparece como *Required*.

![Paso 8.6: el job verificar como comprobación obligatoria en el ruleset](imagenes/08_20.png)

![Paso 8.7: pipeline en verde y marcado como Required en la pull request](imagenes/08_22.png)

Se fusiona la pull request. En *Actions* hay dos ejecuciones en verde: la #1, al abrir la pull request, y la #2, por el push a `main` que supone la fusión.

![Paso 8.8: las dos ejecuciones del pipeline en la pestaña Actions](imagenes/08_24.png)

![Paso 8.9: main actualizado e historial con la rama ci/pipeline fusionada](imagenes/08_25.png)

---

## Paso 9. Pipeline en rojo y en verde

> Romper el código a propósito, comprobar que el pipeline falla, leer el registro de error, corregirlo y verificar que vuelve a pasar.

### Respuesta

**1. Romper el código.** En la rama `test/pipeline-rojo` se cambia un signo, de modo que la función suma el descuento en lugar de restarlo:

```js
return redondear(precio * (1 + porcentaje / 100));   // antes: (1 - porcentaje / 100)
```

El linter no lo detecta, porque el código es válido: es un error de lógica.

![Paso 9.1: el linter pasa; commit y subida de la rama](imagenes/09_02.png)

**2. Comprobar que falla.** En la pull request, el pipeline sale en rojo y el botón de fusión queda desactivado.

![Paso 9.2: pipeline en rojo y fusión bloqueada en la pull request](imagenes/09_03.png)

Se ha detenido en «Ejecutar las pruebas», y los pasos siguientes no se ejecutan.

![Paso 9.3: el job se detiene en el paso de las pruebas](imagenes/09_04.png)

**3. Leer el registro de error:**

- `pass 6`, `fail 1`: falla una sola prueba, «aplicarDescuento resta el porcentaje».
- `65.97 !== 53.97`: la función devuelve 65.97 y se esperaba 53.97.
- 65.97 es 59.97 **más** un 10 %, así que está sumando el porcentaje en vez de restarlo: el error está en el signo de la fórmula.
- `exit code 1`: las pruebas terminan con error y por eso se detiene el pipeline.

![Paso 9.4: registro del paso de pruebas con el error](imagenes/09_05.png)

**4. Corregirlo.** Se restaura el signo, se comprueba en local que pasan las 7 pruebas y se sube a la misma rama.

```js
return redondear(precio * (1 - porcentaje / 100));   // signo corregido
```

![Paso 9.5: pruebas en verde en local, commit y subida de la corrección](imagenes/09_07.png)

**5. Verificar que vuelve a pasar.** El pipeline se ejecuta de nuevo, sale en verde y permite fusionar.

![Paso 9.6: pipeline de nuevo en verde y fusión permitida](imagenes/09_08.png)

---

## Paso 10. Versión `v1.0.0` y `CHANGELOG.md`

> Etiquetar la versión `v1.0.0` y redactar un `CHANGELOG.md` con el formato Keep a Changelog.

### Respuesta

El `CHANGELOG.md` sigue el formato *Keep a Changelog*: versiones con fecha, de la más reciente a la más antigua, y cambios agrupados por tipo (*Added*, *Changed*…). El error del paso 9 no aparece porque se corrigió antes de publicar la versión. Se incorpora mediante una pull request, ya que `main` está protegida.

![Paso 10.1: pull request del CHANGELOG con el pipeline en verde](imagenes/10_02.png)

Se crea la etiqueta con `git tag -a v1.0.0`. La opción `-a` la hace anotada: guarda autor, fecha y mensaje. Se sube con `git push origin v1.0.0`, porque un `git push` normal no incluye las etiquetas.

![Paso 10.2: creación y subida de la etiqueta anotada v1.0.0](imagenes/10_04.png)

A partir de la etiqueta se publica una *release* en GitHub con las notas del CHANGELOG.

![Paso 10.3: release v1.0.0 con las notas del CHANGELOG](imagenes/10_07.png)

**Historial completo de ramas y confirmaciones:**

| Rama | Contenido | Integración |
|---|---|---|
| `feature/impuestos` | Cálculo de impuestos | Pull request #1 (paso 4) |
| `feature/impuestos` | Cambio que provoca el conflicto | Fusión en local, commit `736ee85` (paso 5) |
| `ci/pipeline` | Linter, pruebas y flujo | Pull request #2 (paso 8) |
| `test/pipeline-rojo` | Error y corrección | Pull request #3 (paso 9) |
| `docs/changelog` | CHANGELOG | Pull request #4 (paso 10) |

![Paso 10.4: historial completo de ramas y commits con la etiqueta v1.0.0](imagenes/10_09.png)

---

## Cuestiones

### 1. ¿Qué diferencia hay entre el manifiesto y el fichero de bloqueo, y por qué ambos se versionan?

El **manifiesto** (`package.json`) declara qué necesita el proyecto y en qué **rango** de versiones. Por ejemplo, `"eslint": "^10.15.0"` admite cualquier 10.x igual o superior, pero no la 11. Lo escribe el equipo.

El **fichero de bloqueo** (`package-lock.json`) lo genera npm y anota la versión **exacta** de cada paquete instalado, también de los indirectos.

Se versionan los dos porque se complementan: el manifiesto dice qué dependencias hay y el bloqueo garantiza que en cualquier equipo, en el pipeline y en producción se instale exactamente lo mismo. Sin él, una actualización menor de una dependencia indirecta podría romper el proyecto.

---

### 2. ¿Por qué es mala idea reescribir con rebase el historial de una rama que ya han descargado otras personas?

Porque `git rebase` no mueve los commits: crea **commits nuevos**, con otro identificador, que sustituyen a los originales. Quienes ya descargaron la rama conservan los antiguos, y las dos historias dejan de coincidir.

Para subir la versión reescrita hay que forzar el push, y cuando los demás actualizan aparecen commits duplicados y conflictos, e incluso se puede perder su trabajo en el remoto.

Por eso solo se usa con commits que no se han compartido. En una rama compartida se integra con `merge` y se deshace con `git revert`, que no reescriben el historial.

---

### 3. ¿Qué habría pasado si el fichero con las claves hubiera llegado a confirmarse? Describe los pasos de respuesta.

Las claves quedarían en el historial de Git, y borrar el fichero en el commit siguiente no lo arregla: cualquiera que clone el repositorio puede recuperar el commit anterior.

Pasos de respuesta:

1. **Revocar y cambiar las claves.**
2. **Revisar si se han usado**, en los registros del servicio, por si hubo accesos indebidos.
3. **Limpiar el historial** con herramientas como `git filter-repo` o BFG, y subirlo forzando el push. Para eso hay que desactivar un momento la protección de la rama, y los colaboradores tienen que volver a clonar el repositorio.
4. **Evitar que se repita:** `.env` en el `.gitignore`, *Push protection* activada y, para el pipeline, guardar las claves en *Secrets* de GitHub Actions.

---

### 4. ¿Qué comprueba exactamente tu pipeline y qué otra comprobación añadirías antes de permitir el despliegue?

Comprueba, en cada pull request y en cada push a `main`:

1. **Que las dependencias se instalan de forma reproducible:** `npm ci` falla si `package.json` y `package-lock.json` no coinciden.
2. **Que el código cumple las reglas del linter:** errores de sintaxis, variables sin usar o no definidas…
3. **Que las funciones calculan bien:** 7 pruebas unitarias, que detectan errores de lógica que el linter no ve.
4. **Que la documentación se puede generar** con JSDoc, y la guarda como artefacto.

Antes de permitir el despliegue añadiría:

- **Auditoría de dependencias** (`npm audit --audit-level=high`), para que falle si alguna tiene una vulnerabilidad conocida.
- **Cobertura mínima de pruebas.** Ahora cubren el 97 % de `precios.js`; se podría exigir, por ejemplo, un 90 %.

---

### 5. ¿Qué ventaja tiene generar la documentación en el pipeline en lugar de a mano en el equipo de cada uno?

- **Siempre coincide con el código:** no puede quedar desactualizada porque alguien olvide regenerarla.
- **Es reproducible:** se genera igual en cada ejecución, en una máquina limpia y con la misma versión de JSDoc.
- **Está disponible para cualquiera:** se descarga desde GitHub sin instalar nada.
- **Sirve de comprobación:** si no se puede generar, el pipeline falla y se detecta antes de fusionar.
