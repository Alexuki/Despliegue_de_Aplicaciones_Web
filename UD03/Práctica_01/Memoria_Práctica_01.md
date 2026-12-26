# Práctica 1 — Diagnóstico de la resolución de nombres

| **Alumno** | Alejandro Martínez Corral |
|---|---|
| **Módulo** | Despliegue de Aplicaciones Web |
| **Unidad** | UD3 Servicios de red implicados en el despliegue: DNS |

> **Solo consultas normales**
>
> El DNS de **iessanclemente.net** es público y se consulta igual desde casa que desde el centro. Todas las consultas de esta práctica son consultas normales con `dig`: no se han intentado transferencias de zona (AXFR) ni ningún tipo de escaneo, y no se han probado nombres al azar.

---

## Comando `dig`

### Conceptos

<table>
<tr><td><b>Intermediario local</b></td><td>Programa del propio equipo que recibe las consultas y las reenvía al servidor recursivo, sin buscar él la respuesta. En Ubuntu es <code>systemd-resolved</code>, en <code>127.0.0.53</code> (paso 1).<br>Se usa para que los programas pregunten siempre a la misma dirección, aunque cambie la red (cable, wifi, VPN) y con ella el recursivo. Además, guarda una caché y lee el fichero <code>/etc/hosts</code></td></tr>
<tr><td><b>Servidor recursivo</b></td><td>Busca la respuesta por el cliente, preguntando a otros servidores, y la guarda en caché. Suele ser el del proveedor o uno público</td></tr>
<tr><td><b>Servidor autoritativo</b></td><td>Tiene la zona de un dominio y da la respuesta definitiva sobre él</td></tr>
<tr><td><b>Referencia</b></td><td>Respuesta de un servidor que no sabe la respuesta, pero indica a quién preguntar: «no lo sé, pregunta a estos servidores». Lo hace con registros <code>NS</code>. La dan la raíz y los TLD</td></tr>
<tr><td><b>TTL</b></td><td>Segundos que una respuesta puede guardarse en caché</td></tr>
</table>

### Opciones usadas

<table>
<tr><td><b><code>@servidor</code></b></td><td>Pregunta a ese servidor. Sin ella, al que indica <code>/etc/resolv.conf</code>: en Ubuntu, el intermediario local <code>127.0.0.53</code></td></tr>
<tr><td><b><code>nombre TIPO</code></b></td><td>Qué nombre y qué tipo de registro se pide (<code>A</code>, <code>MX</code>, <code>NS</code>…). Se pueden pedir varios en una sola orden</td></tr>
<tr><td><b><code>-x IP</code></b></td><td>Resolución inversa: de la IP a su nombre</td></tr>
<tr><td><b><code>+short</code></b></td><td>Muestra solo el dato de cada registro, la última columna</td></tr>
<tr><td><b><code>+noall</code></b></td><td>Oculta toda la salida, para mostrar después solo lo que interesa</td></tr>
<tr><td><b><code>+question</code><br><code>+answer</code><br><code>+authority</code></b></td><td>Muestran solo esas secciones de la respuesta</td></tr>
<tr><td><b><code>+comments</code></b></td><td>Muestra la cabecera, con el estado y las banderas</td></tr>
</table>

### La respuesta de `dig`

#### Registros

Lo que devuelve un servidor DNS son **registros**. Un registro es cada dato que guarda el DNS sobre un nombre: por ejemplo, la IP de `iessanclemente.net` (registro `A`) o su servidor de correo (registro `MX`). La zona de un dominio es la lista de todos sus registros, y cada respuesta trae los que se han pedido.

Cada registro ocupa una línea con cinco columnas. Por ejemplo:

<div style="font-family: monospace; white-space: pre; font-size: 0.72em; line-height: 1.4; background: #f6f8fa; color: #24292f; padding: 10px 12px; border: 1px solid #d0d7de; border-radius: 6px; overflow-x: auto;"><b style="color:#e67e22">nombre                  TTL     clase   tipo    dato</b>
iessanclemente.net.     3600    IN      A       193.144.43.238
iessanclemente.net.     3600    IN      MX      1 aspmx.l.google.com.</div>

- El registro `A` dice que la IP del dominio es `193.144.43.238`.
- El registro `MX` dice que su correo lo recibe `aspmx.l.google.com`, con prioridad 1.

<table>
<tr><td><b>Nombre</b></td><td>A qué nombre pertenece el dato. Termina en punto porque es el nombre completo</td></tr>
<tr><td><b>TTL</b></td><td>Segundos que se puede guardar en caché (3600 = 1 hora)</td></tr>
<tr><td><b>Clase</b></td><td>Casi siempre <code>IN</code>, Internet</td></tr>
<tr><td><b>Tipo</b></td><td>Qué es el dato: <code>A</code> (IPv4), <code>AAAA</code> (IPv6), <code>MX</code> (correo), <code>NS</code> (servidores de la zona)…</td></tr>
<tr><td><b>Dato</b></td><td>El valor: una IP, el nombre de un servidor… Puede tener varias partes: en <code>MX</code>, la prioridad y el servidor</td></tr>
</table>

#### Partes de la respuesta

Ejemplo: `dig iessanclemente.net MX`, los servidores de correo del centro:

<div style="font-family: monospace; white-space: pre; font-size: 0.72em; line-height: 1.4; background: #f6f8fa; color: #24292f; padding: 10px 12px; border: 1px solid #d0d7de; border-radius: 6px; overflow-x: auto;">; &lt;&lt;&gt;&gt; DiG 9.20.24-1ubuntu0.5-Ubuntu &lt;&lt;&gt;&gt; iessanclemente.net MX       <b style="color:#1f6feb">← [1] orden</b>
;; global options: +cmd
;; Got answer:
;; -&gt;&gt;HEADER&lt;&lt;- opcode: QUERY, status: NOERROR, id: 4241              <b style="color:#1f6feb">← [2] estado</b>
;; flags: qr rd ra; QUERY: 1, ANSWER: 5, AUTHORITY: 0, ADDITIONAL: 1  <b style="color:#1f6feb">← [2] banderas</b>
&nbsp;
;; OPT PSEUDOSECTION:                                                 <b style="color:#1f6feb">← [3] opciones</b>
; EDNS: version: 0, flags:; udp: 65494
;; QUESTION SECTION:                                                  <b style="color:#1f6feb">← [4] pregunta</b>
;iessanclemente.net.  IN  MX
&nbsp;
;; ANSWER SECTION:                                                    <b style="color:#1f6feb">← [5] respuesta</b>
iessanclemente.net.  3600  IN  MX  1 aspmx.l.google.com.              <b style="color:#e67e22">← registro</b>
iessanclemente.net.  3600  IN  MX  10 alt4.aspmx.l.google.com.        <b style="color:#e67e22">← registro</b>
iessanclemente.net.  3600  IN  MX  10 alt3.aspmx.l.google.com.        <b style="color:#e67e22">← registro</b>
iessanclemente.net.  3600  IN  MX  5 alt1.aspmx.l.google.com.         <b style="color:#e67e22">← registro</b>
iessanclemente.net.  3600  IN  MX  5 alt2.aspmx.l.google.com.         <b style="color:#e67e22">← registro</b>
                                                                      <b style="color:#1f6feb">← [6] autoridad</b>
;; Query time: 18 msec                                                <b style="color:#1f6feb">← [7] datos de dig</b>
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)
;; WHEN: Tue Dec 22 11:08:47 CET 2026
;; MSG SIZE  rcvd: 165</div>

<table style="margin-top: 15px" >
<tr><td style="white-space: nowrap"><b>[1] Orden</b></td><td>La versión de <code>dig</code> y la orden escrita</td></tr>
<tr><td style="white-space: nowrap"><b>[2] Cabecera</b></td><td>El <b>estado</b> (<code>status</code>), las <b>banderas</b> (<code>flags</code>) y cuántos registros trae cada sección (por ejemplo, <code>ANSWER: 5</code>)</td></tr>
<tr><td style="white-space: nowrap"><b>[3] Opciones</b></td><td>Datos técnicos del mensaje. Son parte de ADDITIONAL, una sección con datos extra, como las IP de los servidores <code>NS</code> de una referencia</td></tr>
<tr><td style="white-space: nowrap"><b>[4] QUESTION</b></td><td>La pregunta, repetida: qué nombre y qué tipo se ha pedido</td></tr>
<tr><td style="white-space: nowrap"><b>[5] ANSWER</b></td><td>La respuesta: los registros pedidos</td></tr>
<tr><td style="white-space: nowrap"><b>[6] AUTHORITY</b></td><td>Quién manda sobre el nombre. Solo aparece cuando no hay respuesta, y puede llevar:<br>· <code>NS</code>: «no lo sé, pregunta a estos servidores»<br>· <code>SOA</code>: «no existe», con la ficha de la zona que lo dice<br>Aquí está vacía, porque hay respuesta (<code>AUTHORITY: 0</code>)</td></tr>
<tr><td style="white-space: nowrap"><b>[7] Datos de <code>dig</code></b></td><td>Lo que tardó, qué servidor respondió, cuándo y el tamaño, medidos por <code>dig</code></td></tr>
</table>

El servidor envía un mensaje con los datos, y `dig` lo convierte en el texto de arriba. Los comentarios que pueda tener el fichero de zona del servidor no se envían y no aparecen. Cada línea puede comenzar de estas formas:

<table>
<tr><td><b>Sin nada delante</b></td><td>Un <b>registro</b>, con sus cinco columnas. Con <code>+short</code> solo sale el dato</td></tr>
<tr><td><b><code>;;</code></b></td><td>Información de <b><code>dig</code></b>: la cabecera, los títulos de las secciones y los datos</td></tr>
<tr><td><b><code>;</code></b></td><td>Otras líneas que no son registros: la orden, las opciones y la pregunta</td></tr>
</table>

### Banderas y estados

Las **banderas** aparecen en la línea `flags:` de la cabecera. Las más habituales son:

<table>
<tr><td><b><code>qr</code></b>&nbsp;<i>(Query/Response)</i></td><td>Es una respuesta</td></tr>
<tr><td><b><code>rd</code></b>&nbsp;<i>(Recursion&nbsp;Desired)</i></td><td>El cliente pidió que el servidor buscara la respuesta por él. <code>dig</code> lo pide siempre</td></tr>
<tr><td><b><code>ra</code></b>&nbsp;<i>(Recursion&nbsp;Available)</i></td><td>El servidor ofrece esa búsqueda: es un recursivo</td></tr>
<tr><td><b><code>aa</code></b>&nbsp;<i>(Authoritative&nbsp;Answer)</i></td><td>Respuesta autoritativa: viene del servidor que tiene la zona, no de una caché</td></tr>
<tr><td><b><code>ad</code></b>&nbsp;<i>(Authenticated&nbsp;Data)</i></td><td>Respuesta comprobada: el recursivo ha verificado con firmas de seguridad (DNSSEC) que los datos son auténticos</td></tr>
</table>

El **estado** aparece en `status:`, en la otra línea de la cabecera. Los más habituales son:

- **`NOERROR`** (*No Error*): correcto. Con `ANSWER: 0`, el nombre existe pero no tiene registros de ese tipo.
- **`NXDOMAIN`** (*Non-Existent Domain*): el nombre no existe.


---

## Paso 1. Servidor DNS del equipo

> Averigua qué servidor DNS está usando tu equipo (`resolvectl status` en Linux, `ipconfig /all` en Windows, `scutil --dns` en macOS) y explica si es un servidor de tu red, de tu proveedor o un intermediario local.

### Respuesta

Se consultan tres cosas:

- **`resolvectl status`**: los DNS de la tarjeta de red. `| head -11` deja solo las primeras líneas.
- **`/etc/resolv.conf`**: a qué DNS preguntan los programas.
- **`ip route`**: las rutas de red. `| grep default` deja la ruta hacia Internet, con la IP del router y la del equipo.

![Paso 1.1: DNS del equipo](capturas/01_01.png)

*Paso 1.1. Los programas preguntan a 127.0.0.53, el intermediario local, y la tarjeta de red usa el DNS 80.58.61.251, que no es de la red local (192.168.1.x).*

- **`192.168.1.x`** es la **red local**: el router es `192.168.1.1` y el equipo, `192.168.1.63`.
- **`127.0.0.53`** es un **intermediario local**: las direcciones que empiezan por 127 son el propio equipo. Es `systemd-resolved`, el servicio de Ubuntu que recibe las consultas de los programas y las reenvía.
- **`80.58.61.251`** es el servidor al que se reenvían, fuera de la red local.

Para saber de quién es, se busca su nombre con `dig -x`:

![Paso 1.2: resolución inversa del DNS](capturas/01_02.png)

*Paso 1.2. El nombre de 80.58.61.251 termina en `rima-tde.net`, la red de Telefónica de España: el DNS es del proveedor, Movistar.*

**Conclusión:** hay dos servidores en cadena. Los programas preguntan al intermediario local y este, al **recursivo del proveedor**.

```text
programa → 127.0.0.53 (systemd-resolved) → 80.58.61.251 (Movistar) → raíz, TLD y autoritativos
```

---

## Paso 2. Recorrido de una consulta con `dig +trace`

> Ejecuta `dig +trace` sobre un nombre de tres niveles, por ejemplo `www.edu.xunta.gal`. Identifica en la salida la respuesta de la raíz, la del TLD y la del servidor autoritativo, e indica cuántas referencias ha habido.

### Respuesta

Con `+trace`, `dig` hace él mismo el recorrido desde la raíz y muestra lo que contesta cada servidor. `-4` usa solo IPv4 y `+nodnssec` oculta unas firmas de seguridad para simplificar la salida del comando.

![Paso 2: dig +trace de www.edu.xunta.gal](capturas/02_01.png)

*Paso 2.1. Recorrido completo, con dos referencias: la raíz remite a los servidores de `gal` (1.ª) y estos, a los de `xunta.gal` (2.ª). Los de `xunta.gal` ya dan la IP de `www.edu.xunta.gal`.*

Cada bloque termina en una línea `Received … from`, que dice quién ha respondido:

| Bloque | Responde | Qué dice |
|---|---|---|
| 1 | `127.0.0.53` | La lista de servidores raíz desde donde empezar |
| 2 | **Raíz** (`k.root-servers.net`) | «Pregunta a los servidores de `gal`»: **referencia 1** |
| 3 | **TLD `gal`** (`anycast23.irondns.net`) | «Pregunta a los de `xunta.gal`»: **referencia 2** |
| 4 | **Autoritativo** de `xunta.gal` (`a8-65.akam.net`) | La respuesta definitiva |

- **La IP buscada** está en el último bloque: `www.edu.xunta.gal. 28800 IN A 85.91.64.65`. Es el único registro **`A`** (dirección IPv4); los demás son **`NS`**, que solo dicen a qué servidores preguntar.
- **Hay dos referencias**, aunque el nombre tenga tres niveles bajo `gal`, porque `edu` no tiene servidores propios: responden directamente los de `xunta.gal`.

---

## Paso 3. Registros de `iessanclemente.net`

> Consulta los registros NS, SOA, A, AAAA, MX, TXT y CAA del dominio del centro, `iessanclemente.net`. Explica para qué sirve cada uno de los que existan y señala los que no tenga, indicando qué estado y qué secciones devuelve `dig` en ese caso.

### Respuesta

#### Registros que existen

Con `+noall +answer`, `dig` muestra solo los registros.

![Paso 3.1: registros NS, SOA y A](capturas/03_01.png)

*Paso 3.1. El dominio tiene dos servidores NS de `servidoresdns.net`, su SOA y un registro A con su IP.*

![Paso 3.2: registros MX y TXT](capturas/03_02.png)

*Paso 3.2. El correo lo reciben servidores de Google, y los TXT contienen la política SPF y cuatro verificaciones de dominio.*

| Tipo | Qué es | Valor |
|---|---|---|
| **NS** | Nombra un servidor que responde por el dominio (un autoritativo). Hay un `NS` por cada servidor | `dns15` y `dns16.servidoresdns.net`: un proveedor externo, no son del centro. Dos, por si uno falla |
| **SOA** | La ficha de la zona: nombra el servidor primario y da otros datos de la zona. Hay uno solo por zona | Primario `dns15`, responsable `hostmaster@servidoresdns.net`, versión `2007102739` y tiempos |
| **A** | La dirección IPv4 del nombre: a qué máquina hay que conectarse | `193.144.43.238`. Es la misma IP que `www` (paso 7), así que es la de la web. La red es del **CESGA**, como se ve en el paso 5 |
| **MX** | Nombra un servidor que recibe el correo del dominio. El número es la preferencia: se usa primero el más bajo | **Google**: `1 aspmx`, y los demás de reserva |
| **TXT** (SPF) | Un texto con los servidores que pueden enviar correo en nombre del dominio | La IP `193.144.43.254`, los servidores de Google y `msrv-smtp-01.aspl.es` |
| **TXT** (verificaciones) | Un código que demuestra a un servicio externo que el dominio es del centro | Google, Microsoft (`MS=`), OpenAI y Anthropic |


**Los cinco números del SOA** (`2007102739 21600 3600 2419200 1800`):

- `2007102739`: la **versión** de la zona (el serial). Sube con cada cambio.
- `21600`, `3600` y `2419200`: tiempos para los **servidores secundarios**: cada cuánto se actualizan (6 h), cuándo reintentan si fallan (1 h) y cuándo dejan de responder si no pueden actualizarse (28 días).
- `1800`: cuánto guardan las **cachés** un «no existe» (30 minutos).

**Servidores primario y secundarios:**

- **Primario:** es el que nombra el SOA (`dns15`). Guarda la zona **original**, con todos sus registros, y es donde se hacen los cambios.
- **Secundarios:** guardan una **copia**, que actualizan desde el primario cuando sube el serial. Los registros no dicen cuáles son: se deduce que son los demás `NS` (aquí, `dns16`). El papel de cada servidor se define en su propia configuración (en BIND, el fichero `named.conf`).
- **Todos responden igual:** cada uno usa **su propia copia**, sin preguntar al primario cada vez. Por eso, si uno falla, el otro sigue respondiendo.
- **Primario oculto:** lo normal es que el primario también sea uno de los `NS`, como aquí `dns15`. Pero no es obligatorio: en algunas zonas el primario no está en los `NS` y no responde al público. Solo lo usan los secundarios para copiar la zona; así el servidor donde se edita queda protegido de Internet.

**Cómo se sabe qué es cada TXT.** Un `TXT` es texto libre, y se reconoce por **cómo empieza**:

- `v=spf1`: el SPF.
- `google-site-verification=`, `openai-domain-verification=`…: verificaciones, con el nombre del servicio.
- `MS=`: la verificación de Microsoft, con una abreviatura.

Cada servicio busca su texto e ignora los demás.

#### Registros que no existen: AAAA y CAA

- **AAAA**: la dirección **IPv6**.
- **CAA**: qué autoridades pueden emitir **certificados HTTPS** para el dominio.


![Paso 3.3: consulta AAAA sin respuesta](capturas/03_03.png)

*Paso 3.3. `iessanclemente.net` no tiene AAAA: estado NOERROR, ANSWER: 0 y el SOA de la zona en AUTHORITY.*

![Paso 3.4: consulta CAA sin respuesta](capturas/03_04.png)

*Paso 3.4. Tampoco tiene CAA: la misma respuesta negativa.*

- **`status: NOERROR`**: el nombre existe. Si no existiera, sería `NXDOMAIN`.
- **`ANSWER: 0`**: no tiene registros de ese tipo.
- **`AUTHORITY`, con el SOA**: la zona lo adjunta para que el «no hay» pueda guardarse en caché. En su línea hay dos tiempos distintos:
  - el **último valor del dato**, `1800`: lo que pide la zona, 30 minutos como máximo;
  - la **columna TTL**, `600`: lo que de verdad va a durar esta copia. Es menor porque el recursivo de Movistar guarda los «no existe» como máximo 10 minutos. El autoritativo lo daría con 1800.

Qué supone que falten:

- **Sin AAAA**, `iessanclemente.net` no funciona por IPv6 (`www` sí, como se ve en el paso 7).
- **Sin CAA**, cualquier autoridad de certificación puede emitir certificados para el dominio.

---

## Paso 4. TTL en el recursivo y en el autoritativo

> Consulta dos veces seguidas el mismo nombre a un servidor recursivo público (`dig @1.1.1.1`) y compara el TTL de las respuestas. Repite la consulta contra uno de los servidores autoritativos que obtuviste en el paso 3 y compara el TTL y las banderas.

### Respuesta

Se pregunta dos veces lo mismo, con `sleep 10` (10 segundos) entre medias. `+comments` muestra las banderas.

///

#### Recursivo `1.1.1.1`

![Paso 4.1: dos consultas a 1.1.1.1 con TTL completo](capturas/04_01.png)

*Paso 4.1. Primer intento: las dos respuestas dan el TTL completo (3600), porque cada una la ha dado una caché distinta que acababa de pedir el registro.*

En el primer intento el TTL no bajó: `1.1.1.1` no es una sola máquina, sino muchas de Cloudflare con la misma IP, y **cada una tiene su propia caché**. Si la que contesta no tenía el registro, lo pide y da el TTL completo.

![Paso 4.2: el TTL de 1.1.1.1 baja entre las dos consultas](capturas/04_02.png)

*Paso 4.2. Segundo intento: el TTL baja de 3359 a 3348, los 11 segundos que han pasado. Banderas `qr rd ra`, sin `aa`: es una copia en caché.*

Para comprobarlo, se repite la consulta seis veces con `+nsid`, que hace que cada máquina diga su nombre:

![Paso 4.3: qué máquina de 1.1.1.1 responde cada vez](capturas/04_03.png)

*Paso 4.3. En seis consultas responden cuatro grupos de máquinas de Cloudflare en Madrid (`mad06`, `mad05`, `mad01`, `mad07`), cada uno con su propia caché.*

- Las que no tenían el registro dan 3600; `mad01`, que sí lo tenía, da 3446.
- La 1.ª y la 5.ª respuesta son de `mad06`: bajan de 3600 a 3580 en 20 segundos. Es la misma copia.

#### Autoritativo `dns15`

![Paso 4.4: dos consultas al autoritativo dns15](capturas/04_04.png)

*Paso 4.4. El servidor autoritativo `dns15` da TTL 3600 en las dos consultas, con la bandera `aa` y sin `ra`.*

| | Recursivo `1.1.1.1` | Autoritativo `dns15` |
|---|---|---|
| TTL en dos consultas | Baja en el tiempo transcurrido (3359 → 3348) | Siempre 3600 |
| Banderas | `ra` (busca por ti), sin `aa` | `aa` (tiene la zona), sin `ra` |
| Aviso | — | `WARNING: recursion requested but not available` |

- **El TTL del autoritativo no baja** porque no guarda una copia: tiene la zona y siempre da el valor configurado.
- **El `WARNING`** lo escribe `dig`: pidió que se buscara la respuesta por él (`rd`), pero este servidor no lo hace (no tiene `ra`). Solo responde por sus zonas.

---

## Paso 5. Resolución inversa

> Haz la resolución inversa de dos direcciones públicas, por ejemplo `1.1.1.1` y `9.9.9.9`, y explica el nombre en `in-addr.arpa` que se ha consultado.

### Respuesta

`dig -x` convierte la IP en un nombre especial y pide su registro **PTR**, que guarda el nombre de una IP (lo contrario de `A`). `+question` muestra el nombre consultado.

![Paso 5: resolución inversa de tres direcciones](capturas/05_01.png)

*Paso 5.1. `1.1.1.1` es `one.one.one.one` (Cloudflare) y `9.9.9.9` es `dns9.quad9.net` (Quad9). La IP de `iessanclemente.net` no tiene nombre inverso: NXDOMAIN, con el SOA de la zona inversa del CESGA.*

| Dirección | Nombre consultado | PTR |
|---|---|---|
| `1.1.1.1` | `1.1.1.1.in-addr.arpa.` | `one.one.one.one.` (Cloudflare) |
| `9.9.9.9` | `9.9.9.9.in-addr.arpa.` | `dns9.quad9.net.` (Quad9) |
| `193.144.43.238` | `238.43.144.193.in-addr.arpa.` | Ninguno: `NXDOMAIN` |

- **El nombre se forma** con los cuatro números de la IP **al revés**, más `in-addr.arpa`.
- **Se da la vuelta** porque en una IP la red va a la izquierda, y en un nombre de dominio lo general va a la derecha. Así, cada red puede tener la zona de sus direcciones.
- **La IP del centro no tiene nombre.** El SOA que aparece es de `ns1.cesga.es`: la zona inversa es del dueño de las direcciones (el CESGA), no del dueño del dominio.

---

## Paso 6. El fichero hosts frente al DNS

> Añade temporalmente a tu fichero hosts una línea que asocie `www.daw.test` a `127.0.0.1`. Compara el resultado de `getent hosts www.daw.test` (o `ping`) con el de `dig www.daw.test`, explica la diferencia y elimina la línea.

### Respuesta

- **`/etc/hosts`**: lista de nombres e IP del propio equipo, que se consulta **antes** que el DNS.
- **`getent hosts`**: busca un nombre como los programas (el navegador, `ping`): primero en el fichero hosts y después en el DNS.
- **`dig`**: pregunta solo al servidor DNS.

![Paso 6.1: el fichero hosts antes y después de añadir la línea](capturas/06_01.png)

*Paso 6.1. El fichero hosts original y la línea `127.0.0.1 www.daw.test` añadida al final con `sudo tee -a`.*

![Paso 6.2: getent y ping usan el fichero hosts](capturas/06_02.png)

*Paso 6.2. `getent` y `ping` resuelven `www.daw.test` a 127.0.0.1: la dirección sale del fichero hosts.*

`.test` es un dominio reservado para pruebas que no existe en Internet, así que la dirección solo puede salir del fichero hosts.

![Paso 6.3: el DNS responde NXDOMAIN](capturas/06_03.png)

*Paso 6.3. El DNS de Movistar responde NXDOMAIN: el nombre no existe. En cambio, `dig` sin `@` devuelve 127.0.0.1 con TTL 0, porque pregunta a systemd-resolved, que también lee el fichero hosts.*

- **`dig @80.58.61.251`** pregunta al DNS, que no conoce el fichero hosts del equipo: `NXDOMAIN`. Lo dice la propia **raíz** (su SOA aparece en AUTHORITY), porque no existe el TLD `test`. La bandera `ad` indica que la respuesta se ha comprobado con firmas de seguridad.
- **`dig` sin `@`** pregunta a systemd-resolved, que en Ubuntu también lee el fichero hosts. El TTL 0 indica que la respuesta no viene de un servidor DNS: la genera el propio equipo.

| Orden | ¿Lee el fichero hosts? | Resultado |
|---|---|---|
| `getent`, `ping` (y el navegador) | Sí, antes que el DNS | 127.0.0.1 |
| `dig @80.58.61.251` | No | NXDOMAIN |
| `dig` sin `@` (Ubuntu) | Sí, a través de systemd-resolved | 127.0.0.1 |

![Paso 6.4: se borra la línea y getent ya no encuentra el nombre](capturas/06_04.png)

*Paso 6.4. Se elimina la línea con `sudo sed -i`. `getent` ya no encuentra el nombre: no escribe nada y su código de salida (`echo $?`) es 2, «no encontrado».*

---

## Paso 7. Ficha DNS de `iessanclemente.net`

> Reconstruye la ficha DNS de `iessanclemente.net` siguiendo la tabla del apartado 8.5. Para cada necesidad, indica qué registro la cubre, su valor, su TTL y qué servicio o proveedor revela. Además de lo obtenido en el paso 3, consulta las políticas de correo: el registro TXT de `_dmarc.iessanclemente.net` y la clave DKIM de Google, que se publica con el selector `google` en `google._domainkey.iessanclemente.net`; si esa consulta no devuelve nada, el centro ha cambiado de selector: indícalo en la memoria. Añade dos subdominios del centro que uses habitualmente e indica de qué tipo son y adónde apuntan. Termina proponiendo qué registros añadirías y por qué.

### Respuesta

#### Políticas de correo

![Paso 7.1: registros DMARC y DKIM](capturas/07_01.png)

*Paso 7.1. El centro publica una política DMARC y la clave DKIM de Google con el selector `google`, que sigue en uso.*

- **DKIM** (*DomainKeys Identified Mail*): la **clave pública** con la que se comprueba la firma que Google pone en cada correo del centro. El selector `google` sigue en uso, porque la consulta devuelve la clave.
- **DMARC** (*Domain-based Message Authentication, Reporting and Conformance*): qué hacer con el correo que **finge** ser del centro, es decir, que dice venir de `@iessanclemente.net` pero no pasa SPF ni DKIM. `p=quarantine` pide mandarlo a spam, y los informes llegan a `hostmaster@iessanclemente.net`.

**Dónde están estos registros.** Todos están en la zona de `iessanclemente.net`, en sus servidores DNS (`dns15` y `dns16`). Cada registro va **unido a un nombre**: el SPF está en el propio dominio (`@`), pero DKIM y DMARC están en **nombres especiales**, que empiezan por `_`. En el fichero de zona serían más o menos así:

```text
@                   IN  TXT  "v=spf1 ip4:193.144.43.254 include:_spf.google.com …"
google._domainkey   IN  TXT  "v=DKIM1; k=rsa; p=MIIBIjAN…"
_dmarc              IN  TXT  "v=DMARC1; p=quarantine; …"
```

Por ejemplo, para leer la política DMARC, el servidor de correo pregunta a los servidores DNS de `iessanclemente.net` por el registro `TXT` del nombre `_dmarc`, y ellos le devuelven el texto. No hay ninguna máquina llamada `_dmarc`: es solo el nombre bajo el que se guarda ese texto en la zona.

- **`_dmarc`** es un nombre fijo: la política DMARC siempre está ahí.
- **`google._domainkey`** tiene dos partes: `_domainkey` es fijo para las claves DKIM, y `google` es el **selector**, el nombre de la clave. Cada correo firmado indica su selector (`s=google`), y así el servidor sabe en qué nombre buscar la clave.

**Cómo se comprueba un correo.** Lo hace el **servidor de correo que lo recibe** (por ejemplo, Gmail). Si llega un correo de `@iessanclemente.net`, ese servidor hace tres consultas DNS de tipo `TXT`:

1. **SPF** (*Sender Policy Framework*), en `iessanclemente.net`: ¿el servidor que lo envía está en la lista de permitidos?
2. **DKIM**, en `google._domainkey.iessanclemente.net`: con la clave pública, ¿la firma del correo es buena?
3. **DMARC**, en `_dmarc.iessanclemente.net`: si fallan los dos, ¿qué hago? En este caso, mandarlo a spam.

**Cómo funciona la firma DKIM**, simplificado:

- Al **enviar**, Google calcula una **huella** del correo (un resumen de su contenido) y la cifra con la **clave privada** del centro, que solo tiene Google. El resultado es la firma, y va dentro del correo.
- Al **recibir**, el servidor descifra la firma con la **clave pública** del DNS y calcula él mismo la huella del correo que le ha llegado. Si las dos huellas coinciden, el correo es del centro y nadie lo ha cambiado por el camino.

#### Subdominios

![Paso 7.2: subdominios www y manuais.pages](capturas/07_02.png)

*Paso 7.2. `www` tiene registros A y AAAA propios. `manuais.pages` lo cubre el comodín `*.pages`, y `pages` es un alias (CNAME) de `gitlab`: las dos acaban en el servidor GitLab del centro.*

| Subdominio | Tipo | Apunta a |
|---|---|---|
| `www.iessanclemente.net` (la web) | `A` y `AAAA` | La misma IP que el dominio, y también una IPv6 |
| `manuais.pages.iessanclemente.net` (apuntes) | `A`, a través de un comodín | `193.144.43.240`, el GitLab del centro |

**Cómo están en la zona.** Con lo que se ve en la captura, esta parte del fichero de zona sería algo similar a esto:

```text
www       IN  A      193.144.43.238
www       IN  AAAA   2001:720:1210:f310:193:144:43:238
gitlab    IN  A      193.144.43.240
pages     IN  CNAME  gitlab.iessanclemente.net.
*.pages   IN  A      193.144.43.240
```

- `www` tiene su **propio registro**, con su nombre.
- `manuais.pages` **no tiene registro propio**. Lo cubre la última línea, `*.pages`, que es un **comodín**: el `*` vale por **cualquier** nombre. Significa «cualquier cosa terminada en `.pages`, que vaya a `193.144.43.240`».
- `pages` es un **alias** (`CNAME`) de `gitlab`.

**Qué pasa al preguntar por `manuais.pages`:**

1. El servidor busca un registro llamado exactamente `manuais.pages`. No lo hay.
2. Busca un comodín que lo cubra: `*.pages`. Sí lo hay.
3. Responde con la IP del comodín, pero **con el nombre que se le ha preguntado**.

Por eso la respuesta parece un registro propio, y para ver que hay un comodín se pregunta por el nombre `'*.pages.iessanclemente.net'` tal cual, con el asterisco.

**Consecuencia:** todos los nombres terminados en `.pages` van a la misma IP, la del servidor GitLab. Así, cada grupo de GitLab tiene su dirección sin añadir registros. El servidor sabe qué web mostrar por el **nombre** que pide el navegador, no por la IP.

#### Ficha DNS
La columna «Registro» dice el tipo y **en qué nombre** está: `@` es el propio dominio, y `www`, el subdominio. El TTL es el del servidor autoritativo.

| Necesidad | Registro | Valor | TTL | Qué revela |
|---|---|---|---|---|
| Dominio raíz | `A` en `@` | `193.144.43.238` | 3600 | La misma IP que `www`, en la red del CESGA. Sin `AAAA` |
| `www` | `A` y `AAAA` en `www` | La IP del dominio y su IPv6 | 3600 / 1800 | La misma máquina, también por IPv6 |
| API y preproducción | — | No consultados | — | Habría que probar nombres al azar |
| Correo | `MX` y `TXT` (SPF, DKIM, DMARC) | `1 aspmx.l.google.com.` y 4 de reserva; SPF; DKIM `google`; DMARC `quarantine` | 3600 | Correo de Google. También envían `193.144.43.254` y `aspl.es` |
| Verificaciones | `TXT` en `@` | Google, Microsoft, OpenAI y Anthropic | 3600 | Servicios externos que usa el centro |
| Certificados | `CAA` | No existe | — | Puede emitir cualquier autoridad |
| La propia zona | `SOA` y dos `NS` | `dns15` y `dns16.servidoresdns.net` | 86400 | Zona en un proveedor externo |
| Otros | `CNAME` y comodín | `pages` → `gitlab`, `*.pages` → `.240` | 3600 | Un servidor GitLab |

Los tres `TXT` del correo están en nombres distintos: el SPF en `@`, la clave DKIM en `google._domainkey` y el DMARC en `_dmarc` (se explica en «Políticas de correo»).

///

#### Registros que añadiría

| Registro | Ejemplo | Por qué |
|---|---|---|
| `CAA` | `@ IN CAA 0 issue "autoridad.example"` | Que solo la autoridad que emite su certificado pueda emitir certificados del dominio |
| `AAAA` en el dominio | `@ IN AAAA 2001:720:1210:f310:193:144:43:238` | Que el nombre sin `www` también funcione por IPv6 |
| `www` como `CNAME` | `www IN CNAME iessanclemente.net.` | Si cambia el servidor, la IP se cambia en un solo sitio |
| DMARC más estricto | `p=reject` | Rechazar el correo falso en vez de mandarlo a spam |

**Para qué sirve el `CAA`** (*Certification Authority Authorization*):

- Un **certificado** es el **DNI de la web**: dice «este servidor es `iessanclemente.net`», y el navegador lo acepta y pone el candado (HTTPS).
- Lo **emite** (lo crea y lo firma) una **autoridad de certificación**, como Let's Encrypt o Sectigo. Hay muchas, y cualquiera puede emitirlo para cualquier dominio. Si una se equivoca, alguien podría tener un certificado del centro y hacerse pasar por su web.
- El `CAA` es la **lista de autoridades permitidas**. Antes de emitir, la autoridad la consulta y, si no está, se niega. Si no hay lista: puede emitir cualquiera, lo que supone menor protección.

---

## Cuestiones

### 1. ¿Cómo distingues en la salida de `dig` si una respuesta procede del servidor autoritativo o de una caché?

Por las banderas y el TTL:

- **Autoritativo**: lleva `aa`, y su TTL es siempre el configurado en la zona (aquí, 3600).
- **Caché**: no lleva `aa`, y su TTL es menor y baja si se repite la consulta.

---

### 2. ¿Por qué el TTL bajaba entre las dos consultas al servidor recursivo y no al autoritativo?

El recursivo guarda una **copia** y da el tiempo que le queda de vida; cuando llega a 0, la borra y vuelve a preguntar. El autoritativo no tiene una copia, tiene **la zona**, y siempre da el valor configurado.

---

### 3. ¿Por qué `getent` y `dig` dieron resultados distintos en el paso 6? ¿Qué consecuencia tiene al probar un servidor DNS?

`getent` mira primero el fichero `/etc/hosts`, y `dig @servidor` pregunta solo al servidor DNS, que no conoce ese fichero.

**Consecuencia:** para probar un servidor DNS hay que usar `dig @servidor`, que muestra lo que vería cualquier otro equipo. En Ubuntu hace falta la `@`, porque sin ella `dig` también acaba leyendo el fichero hosts. Y si algo funciona solo en un equipo, conviene revisar su fichero hosts.

---

### 4. ¿Podría `iessanclemente.net` resolverse con un registro CNAME? ¿Y `www.iessanclemente.net`? Justifica las dos respuestas.

- **`iessanclemente.net`, no.** Es el nombre principal de la zona y tiene obligatoriamente SOA y NS (y además MX y TXT). Un CNAME no puede convivir con ningún otro registro en el mismo nombre.
- **`www.iessanclemente.net`, sí.** No es el nombre principal de la zona, así que no tiene SOA ni NS. Bastaría con quitar sus `A` y `AAAA` y poner `www IN CNAME iessanclemente.net.`

---

### 5. Vas a trasladar la API a otro servidor la semana que viene. ¿Qué harías con su registro, y cuándo?

1. **Unos días antes**: bajar el TTL del registro, por ejemplo a 300 segundos, para que las cachés guarden la IP poco tiempo.
2. **El día del traslado**: cambiar la IP y comprobar con `dig` que el cambio se ve.
3. **Durante unas horas**: mantener los dos servidores funcionando, por si alguna caché aún tiene la IP antigua.
4. **Después**: volver a subir el TTL.
