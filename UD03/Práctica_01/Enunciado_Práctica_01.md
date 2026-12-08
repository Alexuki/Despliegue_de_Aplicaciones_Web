# Práctica 1 — Diagnóstico de la resolución de nombres

| | |
|---|---|
| **Duración** | 2 horas de trabajo autónomo |
| **Criterios** | CA5.1, CA5.2 |
| **Objetivo** | Observar el funcionamiento real del DNS desde el lado del cliente y reconstruir la ficha DNS de un dominio real, el del centro. |
| **Entorno** | Linux con `dig` instalado (paquete `bind9-dnsutils`), WSL en Windows, o el contenedor cliente de la Práctica 2. |

*IES San Clemente · 2026/2027 · MP0614 Despliegue de Aplicaciones Web · UD3 Servicios de red implicados en el despliegue: DNS*

## Desarrollo

1. Averigua qué servidor DNS está usando tu equipo (`resolvectl status` en Linux, `ipconfig /all` en Windows, `scutil --dns` en macOS) y explica si es un servidor de tu red, de tu proveedor o un intermediario local.
2. Ejecuta `dig +trace` sobre un nombre de tres niveles, por ejemplo `www.edu.xunta.gal`. Identifica en la salida la respuesta de la raíz, la del TLD y la del servidor autoritativo, e indica cuántas referencias ha habido.
3. Consulta los registros NS, SOA, A, AAAA, MX, TXT y CAA del dominio del centro, `iessanclemente.net`. Explica para qué sirve cada uno de los que existan y señala los que no tenga, indicando qué estado y qué secciones devuelve `dig` en ese caso.
4. Consulta dos veces seguidas el mismo nombre a un servidor recursivo público (`dig @1.1.1.1`) y compara el TTL de las respuestas. Repite la consulta contra uno de los servidores autoritativos que obtuviste en el paso 3 y compara el TTL y las banderas.
5. Haz la resolución inversa de dos direcciones públicas, por ejemplo `1.1.1.1` y `9.9.9.9`, y explica el nombre en `in-addr.arpa` que se ha consultado.
6. Añade temporalmente a tu fichero hosts una línea que asocie `www.daw.test` a `127.0.0.1`. Compara el resultado de `getent hosts www.daw.test` (o `ping`) con el de `dig www.daw.test`, explica la diferencia y elimina la línea.
7. Reconstruye la ficha DNS de `iessanclemente.net` siguiendo la tabla del apartado 8.5. Para cada necesidad, indica qué registro la cubre, su valor, su TTL y qué servicio o proveedor revela. Además de lo obtenido en el paso 3, consulta las políticas de correo: el registro TXT de `_dmarc.iessanclemente.net` y la clave DKIM de Google, que se publica con el selector `google` en `google._domainkey.iessanclemente.net`; si esa consulta no devuelve nada, el centro ha cambiado de selector: indícalo en la memoria. Añade dos subdominios del centro que uses habitualmente e indica de qué tipo son y adónde apuntan. Termina proponiendo qué registros añadirías y por qué.

> **Solo consultas normales**
>
> El DNS de `iessanclemente.net` es público y se consulta igual desde casa que desde el centro. Haz únicamente consultas normales con `dig`, `nslookup` o `host`, como las de los pasos anteriores. No intentes transferencias de zona (AXFR) ni ningún tipo de escaneo: no hacen falta para la práctica y no se aceptan como evidencia. Los valores pueden cambiar durante el curso; cuentan los de tus capturas.

## Cuestiones para la memoria

1. ¿Cómo distingues en la salida de `dig` si una respuesta procede del servidor autoritativo o de una caché?
2. ¿Por qué el TTL bajaba entre las dos consultas al servidor recursivo y no al autoritativo?
3. ¿Por qué `getent` y `dig` dieron resultados distintos en el paso 6? ¿Qué consecuencia tiene al probar un servidor DNS?
4. ¿Podría `iessanclemente.net` resolverse con un registro CNAME? ¿Y `www.iessanclemente.net`? Justifica las dos respuestas.
5. Vas a trasladar la API a otro servidor la semana que viene. ¿Qué harías con su registro, y cuándo?

## Entregable

Memoria con las capturas de los pasos 1 a 6, la ficha DNS del paso 7 y las respuestas a las cinco cuestiones.

> **Antes de entregar, revisa cada captura**
>
> - [ ] Se ve el prompt del sistema.
> - [ ] Se ve la orden completa, sin recortar.
> - [ ] Lleva un pie que dice a qué paso corresponde y qué demuestra.
