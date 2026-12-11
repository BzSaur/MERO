# Contenedores

**En pocas palabras.** Este documento describe las piezas que forman el sistema al ejecutarse: los contenedores, los puertos que exponen y la forma en que se comunican entre sí. Explica cómo entran los usuarios por un proxy, cómo la API y la aplicación web acceden a la base de datos y a un sistema externo, y cómo se despliegan. Sirve como mapa de infraestructura antes de leer el detalle de cada aplicación.

Este documento describe los contenedores del sistema, los puertos que expone, cómo se comunican entre sí y cómo se despliegan. El detalle de cada aplicación está en [componentes/api-principal-nestjs.md](../componentes/api-principal-nestjs.md) y [componentes/aplicacion-web-express-y-ejs.md](../componentes/aplicacion-web-express-y-ejs.md). El contexto externo está en [contexto](contexto.md).

## Diagrama de componentes

Componentes del sistema y de cuáles depende cada uno según sus imports: por dónde entran los usuarios, dónde viven los datos y con qué sistemas externos habla.

```mermaid
flowchart LR
  usuarios(["Usuarios"])
  c1["API principal (NestJS)"]
  c2["Autenticación y autorización"]
  c3["Usuarios"]
  c4["Empleados y sincronización con VITA"]
  c5["Catálogos"]
  c6["Asignaciones"]
  c7["Capturas y rechazos"]
  c8["Métricas"]
  c9["Auditoría"]
  c11["Modelo de datos (Prisma)"]
  c12["Aplicación web (Express y EJS)"]
  datos[("Base de datos")]
  c1 --> c2
  c1 --> c6
  c1 --> c7
  c1 --> c9
  c3 --> c2
  c7 --> c2
  c8 --> c2
  c4 --> c2
  c5 --> c2
  c9 --> c2
  c6 --> c2
  usuarios --> c12
  usuarios --> c3
  usuarios --> c7
  usuarios --> c8
  usuarios --> c4
  usuarios --> c5
  usuarios --> c2
  usuarios --> c9
  usuarios --> c6
  c11 --> datos
```

## Vista general

El sistema corre como un stack de Docker Compose con cinco contenedores. Cuatro forman el stack de la aplicación y uno, el túnel de Cloudflare, corre en un stack separado (`infra/docker/docker-compose.yml`, `infra/docker/docker-compose.tunnel.yml`).

El stack de la aplicación se une a la red externa `erp_erp_network`, donde corre el ERP VITA. El `Makefile` crea esa red si no existe (`Makefile:network-init`).

No hay colas de mensajes ni broker. Ningún servicio de `infra/docker/docker-compose.yml` ni de `infra/docker/docker-compose.tunnel.yml` lo declara.

## Contenedores

| Contenedor | Imagen o build | Puertos (host:contenedor) | Redes | Reinicio |
|---|---|---|---|---|
| `mero-db` | `postgres:16-alpine` (servicio `db`) | `5433:5432` | default | `unless-stopped` |
| `mero-api` | build con `infra/docker/Dockerfile`, etapa `production` (servicio `api`) | `3002:3000` | default, `vita_network` | `unless-stopped` |
| `mero-web` | build con `infra/docker/Dockerfile.web` (servicio `web`) | `4000:4000` | default | `unless-stopped` |
| `mero-nginx` | `nginx:alpine` (servicio `nginx`) | `8080:80`, `8081:8080`, `8082:8090` | default, `vita_network` | `unless-stopped` |
| `mero-cloudflared` | `cloudflare/cloudflared:latest` (servicio `cloudflared`) | Ninguno; usa `network_mode: host` | host | `unless-stopped` |

Fuentes de la tabla: `infra/docker/docker-compose.yml` (servicios `db`, `api`, `web`, `nginx`, redes `default` y `vita_network`), `infra/docker/docker-compose.tunnel.yml` (servicio `cloudflared`).

El puerto `5433` de la base evita el `5432` que usa VITA (`README.md`, sección de variables de entorno). El puerto `8081` del host llega al `8080` del contenedor nginx, que es el proxy hacia VITA. El puerto `8082` llega al `8090` del contenedor nginx, que atiende el protocolo ADMS de los checadores (`infra/docker/nginx/nginx.conf`, bloques `server` de los puertos 80, 8080 y 8090).

## Imágenes

- **API** (`infra/docker/Dockerfile`): construcción en dos etapas. La primera compila el paquete `@mero/shared` y la API, y genera el cliente Prisma. La segunda copia `dist`, `prisma` y `assets`, y arranca con `infra/docker/entrypoint.sh`. El contenedor expone el puerto 3000.
- **Web** (`infra/docker/Dockerfile.web`): construcción en dos etapas. La segunda etapa fija `NODE_ENV=production`, copia `apps/web/` y ejecuta `node apps/web/app.js` en el puerto 4000.

Al iniciar el contenedor de la API, las migraciones se aplican solas (`README.md`, sección de Prisma, y la descripción de `infra/docker/entrypoint.sh` en la estructura del proyecto). La semilla inicial solo corre si `RUN_SEED` vale `true` (`infra/docker/docker-compose.yml`, servicio `api`; `Makefile:up-seed`).

## Comunicación entre contenedores

### Entrada desde el navegador

Las peticiones entran por `mero-nginx` en el puerto 8080 del host (`infra/docker/nginx/nginx.conf`, bloque `server` del puerto 80):

- `/api/` se envía a `http://api:3000`.
- `/api/metricas/stream` se envía a la API con el buffer desactivado y `proxy_http_version 1.1`. Así llega el flujo SSE sin retenerse (mismo archivo, bloque `location /api/metricas/stream`).
- Cualquier otra ruta se envía a `http://web:4000`.

### Web hacia API

`mero-web` llama a la API con la variable `API_URL=http://api:3000/api`, definida en el servicio `web` de `infra/docker/docker-compose.yml`. El contenedor web espera a que la API esté sana (`depends_on` con `service_healthy`). La capa de pantallas no accede a la base; ver [aplicación web](../componentes/aplicacion-web-express-y-ejs.md).

### API hacia base de datos

`mero-api` depende de `mero-db` con la condición `service_healthy`. El healthcheck de `db` ejecuta `pg_isready` contra `POSTGRES_USER` y `POSTGRES_DB` (`infra/docker/docker-compose.yml`, servicios `db` y `api`). El acceso a datos se describe en [modelo de datos](../componentes/modelo-de-datos-prisma.md).

### API hacia VITA

La API lee la base de VITA con las variables `VITA_DB_*` en `apps/api/src/empleados/vita-sync.service.ts`. La sincronización corre cada 5 minutos (`apps/api/src/empleados/vita-sync.service.ts:79`). Ver [empleados y sincronización con VITA](../componentes/empleados-y-sincronizacion-con-vita.md).

### API hacia correo

El envío de códigos QR usa SMTP o Microsoft Graph, según `MAIL_PROVIDER` (`apps/api/src/empleados/empleados.controller.ts`). Las variables están en [configuración](../referencia/configuracion.md).

### Nginx hacia VITA

El proxy del puerto 8080 envía todo el tráfico a `http://erp_rh_app:3001`. El proxy del puerto 8090 envía solo las rutas `/iclock/` a ese mismo destino. Cualquier otra ruta de ese servidor responde 404 (`infra/docker/nginx/nginx.conf`, bloques `server` de los puertos 8080 y 8090). Ambos destinos resuelven por la red `erp_erp_network`, a través del resolver `127.0.0.11` de nginx.

### Túnel de Cloudflare

El stack del túnel usa `network_mode: host` y recibe el token desde `CLOUDFLARE_TUNNEL_TOKEN` (`infra/docker/docker-compose.tunnel.yml`, servicio `cloudflared`). Ese archivo no define rutas de destino dentro del repositorio.

## Almacenamiento

| Recurso | Dónde | Uso |
|---|---|---|
| Volumen `pgdata` | `mero-db`, en `/var/lib/postgresql/data` | Datos de PostgreSQL |
| Volumen `backups` | `mero-db`, en `/backups` | Copias de respaldo (`infra/docker/docker-compose.yml`) |
| Carpeta `apps/api/QR` | Montada en `mero-api` en `/app/apps/api/QR` | Archivos de códigos QR (`infra/docker/docker-compose.yml`, servicio `api`) |

Los respaldos los genera `scripts/backup_pg.sh` y la restauración la realiza `scripts/restore_pg.sh`. Ambos scripts operan sobre el volumen `backups` de `mero-db`. Ver también [despliegue](../desarrollo/despliegue.md).

## Tareas programadas

El sistema no tiene colas ni tareas por horario. El inventario del sistema registra 0 tareas programadas. Los procesos se ejecutan al recibir una petición en la API y no tienen contenedor propio.

El listado de tareas está en [tareas programadas](../referencia/tareas.md).

## Tiempo real

Las métricas en vivo llegan por SSE a través de `/api/metricas/stream`. Nginx desactiva el buffer para esa ruta (`infra/docker/nginx/nginx.conf`). La descripción del componente está en [API principal](../componentes/api-principal-nestjs.md).

## Despliegue

- `make deploy` ejecuta `scripts/deploy_smart.sh`. Ese script hace `git pull` de `origin/main` y reconstruye solo los servicios tocados (`Makefile:deploy`, `README.md`, sección de deploy).
- El túnel no se toca en el deploy normal. Los comandos del stack de la aplicación no lo detienen (`Makefile:down`, `README.md`, sección de deploy).
- Los comandos completos y el orden de arranque están en [despliegue](../desarrollo/despliegue.md) y [arrancar](../desarrollo/arrancar.md).

## Estado de ejecución

Lo que exige ejecutar el sistema, como el consumo de recursos o el comportamiento bajo carga, está en [estado real](../verdad/estado-real.md).
