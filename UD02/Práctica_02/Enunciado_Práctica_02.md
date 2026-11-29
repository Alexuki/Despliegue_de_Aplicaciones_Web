# Práctica 2 — Git, documentación e integración continua

## Desarrollo

1. Crear un repositorio con un proyecto mínimo en JavaScript o PHP: dos o tres funciones con sentido, por ejemplo un cálculo de precios con impuestos.
2. Añadir un `.gitignore` adecuado y un `README.md` con descripción, requisitos, instalación y uso.
3. Configurar el gestor de paquetes (npm o Composer), instalar una dependencia de desarrollo y comprobar qué ficheros se versionan y cuáles no.
4. Trabajar con ramas: crear `feature/impuestos`, hacer al menos tres confirmaciones con mensajes correctos, y abrir una solicitud de incorporación hacia `main`.
5. Provocar un conflicto a propósito modificando la misma línea en dos ramas, resolverlo y documentar cómo.
6. Documentar las funciones con JSDoc o phpDocumentor y generar el sitio de documentación en `docs/api`.
7. Configurar la protección de la rama principal y describir las medidas de seguridad aplicadas al repositorio: autenticación, permisos, secretos y copias.
8. Crear un flujo de GitHub Actions que, en cada envío y en cada solicitud de incorporación, instale dependencias, pase el linter, ejecute las pruebas y genere la documentación como artefacto.
9. Romper el código a propósito, comprobar que el pipeline falla, leer el registro de error, corregirlo y verificar que vuelve a pasar.
10. Etiquetar la versión `v1.0.0` y redactar un `CHANGELOG.md` con el formato Keep a Changelog.

## Cuestiones para la memoria

1. ¿Qué diferencia hay entre el manifiesto y el fichero de bloqueo, y por qué ambos se versionan?
2. ¿Por qué es mala idea reescribir con rebase el historial de una rama que ya han descargado otras personas?
3. ¿Qué habría pasado si el fichero con las claves hubiera llegado a confirmarse? Describe los pasos de respuesta.
4. ¿Qué comprueba exactamente tu pipeline y qué otra comprobación añadirías antes de permitir el despliegue?
5. ¿Qué ventaja tiene generar la documentación en el pipeline en lugar de a mano en el equipo de cada uno?

## Entregable

Enlace al repositorio y memoria con el historial de ramas y confirmaciones, la resolución del conflicto, capturas del pipeline en verde y en rojo, la documentación generada y las respuestas a las cinco cuestiones.
