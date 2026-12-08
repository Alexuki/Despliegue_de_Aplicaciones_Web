# Práctica 2 — Servidor DNS en contenedor

| | |
|---|---|
| **Duración** | 3 horas de trabajo autónomo |
| **Criterios** | CA5.7, CA5.8 |
| **Objetivo** | Desplegar un servidor BIND 9 en contenedor con una zona directa y una inversa, comprobar que da servicio a una aplicación web y documentar la configuración. |
| **Entorno** | Docker con Docker Compose (apartado 10.1) |

*IES San Clemente · 2026/2027 · MP0614 Despliegue de Aplicaciones Web · UD3 Servicios de red implicados en el despliegue: DNS*

## Estructura del proyecto

El proyecto tiene tres servicios en una red propia: el servidor de nombres, un servidor web mínimo que atiende dos nombres y un contenedor cliente con herramientas de red, configurado para usar nuestro DNS.

```text
practica-dns/
├── compose.yaml
├── config/
│   ├── named.conf
│   ├── db.daw.test
│   └── db.172.30.0
└── web/
    ├── default.conf
    ├── www/index.html
    └── app/index.html
```

`compose.yaml`:

```yaml
services:
  dns:
    image: docker.io/internetsystemsconsortium/bind9:9.20
    # -g: en primer plano y con todos los mensajes en pantalla,
    # para verlos con docker compose logs dns
    entrypoint: ["/usr/sbin/named", "-g", "-u", "bind", "-c", "/etc/bind/named.conf"]
    volumes:
      - ./config:/etc/bind
    ports:
      - "127.0.0.1:5300:53/udp"
      - "127.0.0.1:5300:53/tcp"
    networks:
      lab:
        ipv4_address: 172.30.0.53

  web:
    image: docker.io/library/nginx:alpine
    volumes:
      - ./web/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./web/www:/usr/share/nginx/www:ro
      - ./web/app:/usr/share/nginx/app:ro
    networks:
      lab:
        ipv4_address: 172.30.0.80

  cliente:
    image: docker.io/nicolaka/netshoot
    command: sleep infinity
    dns: 172.30.0.53
    networks:
      lab:

networks:
  lab:
    ipam:
      config:
        - subnet: 172.30.0.0/24
```

El servidor web tiene dos sitios, uno por nombre. Es todo lo que necesitamos de él en esta unidad; la configuración de sitios virtuales se estudia en la UD4. `web/default.conf`:

```nginx
server {
    listen 80;
    server_name www.daw.test daw.test;
    root /usr/share/nginx/www;
}

server {
    listen 80;
    server_name app.daw.test;
    root /usr/share/nginx/app;
}
```

![Figura 3. El escenario de la Práctica 2](imagenes/00-esquema-practica-2.png)

*Figura 3. El escenario de la Práctica 2. Desde el anfitrión se llega al servidor por el puerto 5300; dentro de la red, el cliente consulta al servidor y pide las páginas a la web.*

## Cómo se llega al servidor DNS

En la práctica se consulta al mismo servidor de cuatro formas, según desde dónde se pregunte, y conviene tenerlas claras antes de empezar:

| Desde | Orden | Por qué así |
|---|---|---|
| Tu equipo | `dig @127.0.0.1 -p 5300 www.daw.test` | El puerto 53 del contenedor se publica en el 5300 del anfitrión, porque el 53 puede estar ocupado (apartado 10.2). |
| Tu equipo, en Windows | `nslookup -port=5300 www.daw.test 127.0.0.1` | Windows no trae `dig`. `nslookup` basta para comprobar que el puerto responde; las demás consultas se hacen desde el cliente. |
| El contenedor cliente | `docker compose exec cliente dig www.daw.test` | Está en la red del laboratorio y configurado para usar nuestro DNS: no hace falta indicar servidor ni puerto. |
| El contenedor cliente, a BIND directamente | `docker compose exec cliente dig @172.30.0.53 www.daw.test` | Pregunta a nuestro servidor por su dirección dentro de la red, en el puerto estándar. |

## Desarrollo

1. Crea la estructura del proyecto en un repositorio Git y escribe los ficheros `compose.yaml` y `web/default.conf`, y una página `index.html` distinta en cada sitio.
2. Escribe `config/named.conf` con la lista de confianza, la recursión limitada a ella, las transferencias denegadas y los reenviadores, y declara las dos zonas.
3. Escribe el fichero de la zona directa `daw.test` con los registros SOA, NS, A, CNAME, MX, TXT y CAA, y el de la zona inversa `0.30.172.in-addr.arpa` con sus PTR.
4. Levanta el proyecto con `docker compose up -d` y comprueba con `docker compose ps` que los tres contenedores están en marcha. Valida la configuración y las dos zonas con `named-checkconf` y `named-checkzone` dentro del contenedor (`docker compose exec dns …`) y revisa los registros del servicio con `docker compose logs dns`.
5. Desde el contenedor cliente, consulta directamente al servidor con `docker compose exec cliente dig @172.30.0.53` todos los registros de la zona directa y haz la resolución inversa de las tres direcciones con `dig -x`. Así las capturas son iguales en Windows, macOS y Linux. Después, comprueba una vez desde el anfitrión que el puerto publicado responde: `dig @127.0.0.1 -p 5300 www.daw.test` en Linux, macOS o WSL, o `nslookup -port=5300 www.daw.test 127.0.0.1` en Windows.
6. Desde el contenedor cliente (`docker compose exec cliente sh`), resuelve `www.daw.test` y `app.daw.test` y pide las dos páginas con `curl`. Comprueba que cada nombre devuelve su contenido.
7. Rompe la zona a propósito añadiendo un CNAME en el ápice (`@ IN CNAME web`). Ejecuta `named-checkzone`, interpreta el mensaje de error y deshaz el cambio.
8. Añade un nombre nuevo, `api.daw.test`, como alias de `web`. Incrementa el serial, reinicia el servicio con `docker compose restart dns` y comprueba que el nombre resuelve.
9. Redacta la documentación de las adaptaciones realizadas: tabla de registros con su justificación, decisiones de seguridad de `named.conf` y procedimiento paso a paso para dar de alta un nombre nuevo.

> **Si el contenedor no arranca**
>
> Lo primero es mirar `docker compose logs dns`. Los dos fallos más frecuentes son un error de sintaxis en `named.conf`, que el registro indica con fichero y línea, y un puerto ya ocupado en el anfitrión, que Docker indica al levantar el proyecto. Recuerda que una zona con errores no impide arrancar al servidor: se queda sin cargar y el registro lo dice.

> **Otros dos tropiezos frecuentes**
>
> `dig` responde, pero `curl` o el navegador del anfitrión no encuentran `www.daw.test`. Es lo esperado: el anfitrión no usa nuestro servidor de nombres. Las páginas se piden desde el contenedor cliente (paso 6).
>
> Una consulta agota el tiempo o responde `REFUSED`. Si agota el tiempo, el contenedor `dns` no está en marcha o `named` no ha arrancado: `docker compose ps` y `docker compose logs dns`. Si responde `REFUSED` a un nombre de fuera, revisa la `acl` y `allow-recursion`.

## Cuestiones para la memoria

1. ¿Qué ocurriría si cambiases `allow-recursion` a `any` y publicases el servidor en Internet?
2. ¿Por qué hay que incrementar el serial en cada cambio, si en esta práctica no hay ningún secundario?
3. ¿Es autoritativo el servidor que has montado? ¿Para qué zonas? Justifícalo con la salida de `dig`.
4. Cuando el cliente pide `www.daw.test`, ¿qué servidores intervienen hasta llegar a la respuesta? Compruébalo mirando su `/etc/resolv.conf` y ten en cuenta el DNS interno de Docker.
5. ¿Qué ventajas tiene desplegar el servidor de nombres en un contenedor frente a instalarlo en el sistema?

## Entregable

Enlace al repositorio y memoria con las capturas de los pasos 4 a 8, la documentación del paso 9 y las respuestas a las cinco cuestiones.

> **Antes de entregar, revisa cada captura**
>
> - [ ] Se ve el prompt del sistema.
> - [ ] Se ve la orden completa, sin recortar.
> - [ ] Lleva un pie que dice a qué paso corresponde y qué demuestra.
