# Despliegue

**En pocas palabras.** Este documento explica cómo se pone en marcha MERO, desde la primera instalación hasta la actualización de código, el reinicio de servicios, las migraciones de base de datos y los respaldos. El stack de aplicación corre con Docker Compose, mientras que el acceso externo por túnel se gestiona por separado para que pueda reiniciarse sin tocar la aplicación. Sirve a quien opera el sistema para desplegarlo y mantenerlo en funcionamiento a partir de los comandos que el proyecto declara.

Este documento describe el despliegue de MERO con los comandos y archivos que declara el repositorio. El stack de aplicación corre con Docker Compose: los servicios `db`, `api`, `web` y `nginx` están en `infra/docker/docker-compose.yml`. El túnel de Cloudflare está en un archivo separado, `infra/docker/docker-compose.tunnel.yml`. Las variables de entorno se describen en [configuración](../referencia/configuracion.md). La vista de contenedores está en [contenedores](../arquitectura/contenedores.md).

## Piezas del despliegue

| Pieza | Dónde se declara | Función |
|---|---|---|
| Stack de aplicación | `infra/docker/docker-compose.yml` | Servicios `db`, `api`, `web` y `nginx` |
| Túnel | `infra/docker/docker-compose.tunnel.yml` | Servicio `cloudflared` con `network_mode: host` |
| Imagen de la API | `infra/docker/Dockerfile` | Build en dos etapas, `builder` y `production` |
| Imagen de la web | `infra/docker/Dockerfile.web` | Instala dependencias y ejecuta `apps/web/app.js` |
| Proxy inverso | `infra/docker/nginx/nginx.conf` | Tres bloques `server`, en los puertos 80, 8080 y 8090 |
| Comandos | `Makefile` y `package.json:scripts` | Cada comando existe en `package.json` con prefijo `mero:` y en el `Makefile` sin prefijo |

El README indica que en el NAS, con `make` instalado, cada comando `pnpm mero:<comando>` equivale a `make <comando>` (`README.md:Referencia rápida`).

## Requisitos

- Docker Engine 24 o superior y Compose v2 (`README.md:Requisitos`).
- Node.js 20 o superior y pnpm 9 o superior (`README.md:Requisitos`; `package.json:engines`).
- Git, para clonar el repositorio y para `pnpm mero:deploy`.

Las imágenes usan `node:20-alpine` y pnpm 9 (`infra/docker/Dockerfile`, etapa `builder`; `infra/docker/Dockerfile.web`, etapa `builder`).

## Primera instalación

Los pasos siguen el orden de `README.md:Primera instalación`.

```bash
git clone https://github.com/BzSaur/MERO
cd MERO
pnpm install
cp .env.example .env
pnpm mero:init
pnpm mero:tunnel:up
pnpm mero:up
pnpm db:seed
pnpm mero:seed:estandares
docker ps
```

1. **Clonar e instalar dependencias.** `pnpm install` usa el lockfile del monorepo (`package.json`; `pnpm-workspace.yaml`).
2. **Crear `.env`.** Se copia `.env.example` a `.env` y se definen `JWT_SECRET`, `JWT_REFRESH_SECRET` y las credenciales de VITA (`VITA_DB_HOST`, `VITA_DB_PORT`, `VITA_DB_USER`, `VITA_DB_PASSWORD`, `VITA_DB_NAME`). La lista completa está en [configuración](../referencia/configuracion.md). Docker Compose lee `.env` en los servicios `api` y `web` (`infra/docker/docker-compose.yml:api`, `infra/docker/docker-compose.yml:web`).
3. **Crear la red de VITA.** `make network-init` ejecuta `docker network create erp_erp_network` si la red no existe (`Makefile:network-init`). En Compose, la red `vita_network` es externa y usa ese nombre (`infra/docker/docker-compose.yml:networks`). `pnpm mero:init` también crea la red y luego levanta el stack con `--build` (`package.json:mero:init`).
4. **Levantar el túnel.** `pnpm mero:tunnel:up` ejecuta `docker compose -f infra/docker/docker-compose.tunnel.yml --env-file .env up -d` (`package.json:mero:tunnel:up`). El servicio `cloudflared` recibe `TUNNEL_TOKEN` desde `CLOUDFLARE_TUNNEL_TOKEN` (`infra/docker/docker-compose.tunnel.yml:cloudflared`). El README indica que este paso se hace una sola vez (`README.md:Cloudflare Tunnel`).
5. **Levantar la aplicación.** `pnpm mero:up` levanta `db`, `api`, `web` y `nginx` en segundo plano (`package.json:mero:up`; `Makefile:up`). `make up` crea antes la red (`Makefile:up`).
6. **Ejecutar el seed inicial.** `pnpm db:seed` ejecuta el seed desde el host (`package.json:db:seed`, que llama a `prisma:seed` de `apps/api`). `make seed` lo ejecuta dentro del contenedor `mero-api` (`Makefile:seed`). El seed crea áreas, subtareas, modelos y usuarios ADMIN (`apps/api/src/seed.ts`). Según el README, el seed usa upsert (`README.md:Seeds`). Con `make up-seed` el stack se levanta con `RUN_SEED=true` (`Makefile:up-seed`). El servicio `api` recibe `RUN_SEED` con valor por defecto `false` (`infra/docker/docker-compose.yml:api`).
7. **Verificar los servicios.** `docker ps` muestra el estado de los contenedores (ver [Verificación](#verificación)).
8. **Cargar los estándares de producción.** `pnpm mero:seed:estandares` ejecuta `scripts/sql/seed_estandares.sql` dentro de `mero-db` con `psql` (`package.json:mero:seed:estandares`; `Makefile:seed-estandares`). El comentario del `Makefile` indica 429 registros y carga idempotente.

## Actualización de código

`pnpm mero:deploy` ejecuta `sh ./scripts/deploy_smart.sh` (`Makefile:deploy`; `package.json:mero:deploy`). El README describe el comportamiento de ese flujo (`README.md:Deploy normal`):

- Hace `git pull origin main`.
- Si cambió el esquema de Prisma, ejecuta `migrate deploy` y `generate`.
- Reconstruye solo los servicios tocados.
- No toca `cloudflared`.

`pnpm mero:deploy:full` hace `git pull origin main` y luego `docker compose ... up --build -d` sobre todo el stack (`package.json:mero:deploy:full`).

## Reconstruir un servicio

| Comando | Qué ejecuta | Dónde |
|---|---|---|
| `pnpm mero:rebuild:api` | `up -d --build --no-deps api` | `package.json:mero:rebuild:api`; `Makefile:rebuild-api` |
| `pnpm mero:rebuild:web` | `up -d --build --no-deps web` | `package.json:mero:rebuild:web`; `Makefile:rebuild-web` |

La opción `--no-deps` reconstruye solo el servicio indicado. El túnel no se toca (`Makefile:rebuild-api`, comentario de la regla).

## Bajar y levantar el stack

- `pnpm mero:down` baja `db`, `api`, `web` y `nginx`. El túnel sigue activo (`Makefile:down`).
- `pnpm mero:up` vuelve a levantar el stack (`package.json:mero:up`).
- `pnpm mero:tunnel:down` baja `cloudflared` y corta el acceso externo (`Makefile:tunnel-down`).
- `pnpm mero:tunnel:restart` reinicia solo `cloudflared` (`Makefile:tunnel-restart`).

## Migraciones de base de datos

- Al iniciar el contenedor, el `ENTRYPOINT` ejecuta `/entrypoint.sh`, que el README describe como arranque con migraciones (`infra/docker/Dockerfile:ENTRYPOINT`; `README.md:Estructura del proyecto`). El README indica que en producción las migraciones se aplican al iniciar el contenedor (`README.md:Aplicar migraciones en producción`).
- Para aplicar migraciones a mano dentro del contenedor, `make migrate-deploy` ejecuta `npx prisma migrate deploy` en `mero-api` (`Makefile:migrate-deploy`).
- `make generate` y `pnpm db:generate` regeneran el cliente de Prisma (`Makefile:generate`; `package.json:db:generate`). La imagen de la API también ejecuta `npx prisma generate` en la etapa `builder` (`infra/docker/Dockerfile:builder`).
- `pnpm db:migrate` crea una migración nueva y la aplica en desarrollo local (`package.json:db:migrate`; `README.md:Crear una migración nueva`).
- El proyecto declara 3 migraciones. Su detalle está en [modelo de datos](../componentes/modelo-de-datos-prisma.md).

## Respaldos y restauración

- `pnpm mero:backup` ejecuta `scripts/backup_pg.sh` (`package.json:mero:backup`). Según el README, genera un archivo gzip en `infra/docker/backups/` y conserva los respaldos 30 días (`README.md:Backups`).
- El servicio `db` monta el volumen `backups` en `/backups` (`infra/docker/docker-compose.yml:db`).
- `make restore FILE=<ruta>` pasa `FILE` como argumento a `scripts/restore_pg.sh` (`Makefile:restore`). El README indica que también se puede editar `scripts/restore_pg.sh` para apuntar al archivo (`README.md:Backups`).

## Puertos y accesos

| Servicio | Puerto interno | Puerto en el host | Variable que lo cambia |
|---|---|---|---|
| `db` (PostgreSQL) | 5432 | `DB_PORT`, por defecto 5433 | `infra/docker/docker-compose.yml:db` |
| `api` (NestJS) | 3000 | `API_PORT`, por defecto 3002 | `infra/docker/docker-compose.yml:api` |
| `web` (Express) | 4000 | `WEB_PORT`, por defecto 4000 | `infra/docker/docker-compose.yml:web` |
| `nginx` | 80 | 8080 | `infra/docker/docker-compose.yml:nginx` |
| `nginx` | 8080 | 8081 (proxy hacia VITA) | `infra/docker/docker-compose.yml:nginx` |
| `nginx` | 8090 | 8082 (ruta `/iclock/`) | `infra/docker/docker-compose.yml:nginx` |

El README indica estos accesos después de la instalación (`README.md:Accesos post-instalación`):

- `http://localhost:8080`, web a través de nginx.
- `http://localhost:4000`, web directa.
- `http://localhost:3002/api`, API REST.
- El dominio de Cloudflare, para acceso externo.

El proxy del puerto 80 envía `/api/` a la API y `/` a la web (`infra/docker/nginx/nginx.conf`, bloque `server` de puerto 80). La ruta `/api/metricas/stream` tiene el buffering desactivado para SSE (`infra/docker/nginx/nginx.conf:location /api/metricas/stream`). El bloque de puerto 8090 expone solo `/iclock/` hacia VITA (`infra/docker/nginx/nginx.conf`, bloque `server` de puerto 8090).

## Imágenes de build

- **API** (`infra/docker/Dockerfile`). La etapa `builder` instala dependencias con `--frozen-lockfile`, compila `@mero/shared`, genera el cliente de Prisma y compila `@mero/api`. La etapa `production` copia `node_modules`, `dist`, `prisma` y `assets`. Expone el puerto 3000 y arranca con `/entrypoint.sh`.
- **Web** (`infra/docker/Dockerfile.web`). La etapa `builder` instala dependencias. La etapa `production` fija `NODE_ENV=production`, copia `apps/web/` y ejecuta `node apps/web/app.js` en el puerto 4000.

`pnpm mero:rebuild:api` y `pnpm mero:rebuild:web` reconstruyen estas imágenes (ver [Reconstruir un servicio](#reconstruir-un-servicio)).

## Verificación

- `docker ps` muestra el estado de los servicios. Cada servicio tiene un healthcheck:
  - `db` ejecuta `pg_isready` con el usuario y la base de datos configurados (`infra/docker/docker-compose.yml:db`).
  - `api` consulta `http://localhost:3000/` desde el contenedor, con `start_period` de 30 s (`infra/docker/docker-compose.yml:api`).
- `web` espera a que `api` esté healthy (`infra/docker/docker-compose.yml:web`). `nginx` depende de `api` y `web` (`infra/docker/docker-compose.yml:nginx`).
- Logs: `pnpm mero:logs` sigue todos los servicios, `pnpm mero:logs:api` solo la API y `pnpm mero:logs:web` solo la web (`package.json:scripts`).
- Estudio de la base de datos: `pnpm mero:studio` abre Prisma Studio en `http://localhost:5555` (`package.json:mero:studio`; `README.md:Abrir Prisma Studio`).
- La API ejecuta tareas programadas en su proceso. Su lista está en [tareas programadas](../referencia/tareas.md).

## Desarrollo local

El flujo de desarrollo usa la base de datos en Docker y la API y la web en el host. Los pasos están en [arrancar](arrancar.md). Los scripts son `pnpm dev`, que levanta la API con recarga en caliente (`package.json:dev`), y `pnpm dev:web`, que levanta la web (`package.json:dev:web`).

## Documentos relacionados

- [Arrancar](arrancar.md): puesta en marcha en desarrollo.
- [Configuración](../referencia/configuracion.md): variables de entorno.
- [Contenedores](../arquitectura/contenedores.md): vista de contenedores y comunicación.
- [Tareas programadas](../referencia/tareas.md): tareas que corren dentro de la API.
- [Estado real](../verdad/estado-real.md): comprobaciones que exigen ejecutar el sistema.
