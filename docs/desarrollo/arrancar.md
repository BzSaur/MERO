# Arrancar en local

**En pocas palabras.** Este documento explica cómo instalar el sistema y levantarlo en una máquina de desarrollo. La base de datos corre en Docker, mientras la API y la aplicación web corren en el host con recarga en caliente. También describe cómo cargar datos de prueba, verificar el arranque y probar cada rol.

Este documento describe cómo instalar el sistema, levantarlo en una máquina de desarrollo y probarlo. La base de datos corre en Docker. La API y la aplicación web corren en el host con recarga en caliente. Para el stack de servidor, ver [despliegue](despliegue.md).

## Requisitos

| Herramienta | Versión | Fuente |
|---|---|---|
| Node.js | 20 o superior | `package.json:engines`, `README.md:Requisitos adicionales` |
| pnpm | 9 o superior | `package.json:engines` |
| Docker Engine y Compose v2 | Compose v2 | `README.md:Requisitos` |
| Git | cualquiera reciente | `README.md:Primera instalación` |

La imagen de la API y la de la web usan `node:20-alpine` y `pnpm@9` (`infra/docker/Dockerfile`, `infra/docker/Dockerfile.web`).

## Instalación

El proyecto es un monorepo de pnpm con `apps/api`, `apps/web` y `packages/shared` (`package.json:workspaces`, `README.md:Estructura del proyecto`).

Pasos desde la raíz del repositorio:

```bash
pnpm install
cp .env.example .env
docker compose -f infra/docker/docker-compose.yml up db -d
pnpm db:generate
pnpm db:migrate
pnpm db:seed
```

Cada paso hace lo siguiente:

- `pnpm install` instala las dependencias de todo el monorepo.
- `cp .env.example .env` crea el archivo de variables. Las variables se describen en [configuración](../referencia/configuracion.md).
- `up db -d` levanta solo el servicio `db`, PostgreSQL 16 (`infra/docker/docker-compose.yml:db`).
- `pnpm db:generate` genera el cliente de Prisma desde `apps/api/prisma/schema.prisma`.
- `pnpm db:migrate` crea y aplica las migraciones de `apps/api/prisma/migrations`. Hay 3 migraciones en el proyecto. El modelo de datos está en [modelo de datos](../componentes/modelo-de-datos-prisma.md).
- `pnpm db:seed` ejecuta `apps/api/src/seed.ts`. Crea áreas, subtareas, modelos y usuarios ADMIN iniciales. El seed usa upsert (`README.md:Seeds`).

Las variables `DATABASE_URL`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` y `DB_PORT` deben coincidir con el servicio `db` de Compose. El puerto que Docker expone en el host es `DB_PORT`, con valor por defecto 5433 (`infra/docker/docker-compose.yml:db`). El puerto 5432 queda libre para otra instancia de PostgreSQL en el host.

Las variables `JWT_SECRET` y `JWT_REFRESH_SECRET` firman los tokens de la API. Se leen del entorno (`referencia/configuracion.md`). Los tiempos de vida de los tokens los fijan `JWT_EXPIRES_IN` y `JWT_REFRESH_EXPIRES_IN`. El mecanismo de tokens está en [autenticación y autorización](../componentes/autenticacion-y-autorizacion.md).

## Levantar los servicios

Se abren dos terminales en la raíz del repositorio:

| Terminal | Comando | Servicio | Dirección local |
|---|---|---|---|
| 1 | `pnpm dev` | API NestJS con recarga en caliente (`package.json:scripts.dev`) | `http://localhost:3000/api` |
| 2 | `pnpm dev:web` | Aplicación web Express y EJS (`package.json:scripts.dev:web`) | `http://localhost:4000` |

La web llama a la API con la variable `API_URL`. Su valor por defecto en local es `http://localhost:3000/api` (`referencia/configuracion.md`, `apps/web/routes/admin.js:6`).

Para trabajar con el stack completo en contenedores, `pnpm mero:up` levanta `db`, `api`, `web` y `nginx` con `infra/docker/docker-compose.yml`. En ese modo la API se publica en el puerto `API_PORT` (3002 por defecto), la web en 4000 y nginx en 8080 (`infra/docker/docker-compose.yml:api`, `:web`, `:nginx`).

Alternativa con `make`: `make dev` y `make dev-web` equivalen a los dos comandos de la tabla (`Makefile:dev`, `Makefile:dev-web`). `make up` equivale a `pnpm mero:up` (`Makefile:up`).

## Verificar que arrancó

1. En la terminal de la API aparece el arranque de NestJS sin errores de conexión a la base de datos. Si la API falla al conectar, revisar `DATABASE_URL`.
2. `http://localhost:4000` muestra la pantalla de inicio de sesión (`apps/web/app.js`).
3. Iniciar sesión con un usuario ADMIN creado por el seed. Ver [inicio y cierre de sesión](../producto/funcionalidades/inicio-y-cierre-de-sesion.md).
4. Con el rol ADMIN aparece el panel en `/admin` (`apps/web/routes/admin.js`, [roles](../producto/roles.md)).
5. Con la base en Docker, `docker ps` muestra el servicio `mero-db` en estado healthy (`infra/docker/docker-compose.yml:db`).

Para revisar la base, `pnpm mero:studio` abre Prisma Studio en `http://localhost:5555` (`README.md:Prisma`). Requiere que la base esté corriendo.

## Datos de prueba

| Carga | Comando | Qué carga | Fuente |
|---|---|---|---|
| Seed inicial | `pnpm db:seed` | Áreas, subtareas, modelos y usuarios ADMIN | `apps/api/src/seed.ts` |
| Usuarios | `pnpm db:seed:usuarios` | Usuarios (script definido en la raíz) | `package.json:scripts` |
| Empleados de prueba | `pnpm db:seed:empleados:test` | Empleados de prueba | `apps/api/src/seed-empleados-test.ts` |
| Estándares de producción | `pnpm mero:seed:estandares` | 429 estándares (33 subtareas por 13 modelos) | `scripts/sql/seed_estandares.sql`, `Makefile:seed-estandares` |

El seed de estándares ejecuta el SQL dentro del contenedor `mero-db` con `docker exec`. Requiere que ese contenedor esté levantado. El script es idempotente según `Makefile:seed-estandares`.

Los usuarios ADMIN iniciales se definen en `apps/api/src/seed.ts`. Los usuarios de los roles ENCARGADO y CONSULTOR se crean desde la administración de usuarios ([administración de usuarios](../producto/funcionalidades/administracion-de-usuarios.md)).

## Probar por rol

Cada rol ve un conjunto distinto de pantallas y rutas. Para probar un rol, iniciar sesión con un usuario de ese rol.

| Rol | Pantalla de inicio | Manual |
|---|---|---|
| ADMIN | `/admin` | [manual ADMIN](../producto/manuales/admin.md) |
| ENCARGADO | `/encargado` | [manual ENCARGADO](../producto/manuales/encargado.md) |
| CONSULTOR | `/consultor` | [manual CONSULTOR](../producto/manuales/consultor.md) |

Los roles están en `apps/api/prisma/schema.prisma:Rol` y se describen en [roles](../producto/roles.md). Las rutas que exige cada rol están en [endpoints](../referencia/endpoints.md).

Para probar la API sin la web, las rutas están bajo el prefijo `/api` en `http://localhost:3000/api`. El prefijo lo fija `API_PREFIX`.

## Pruebas automáticas

- Hay 2 archivos de prueba con 8 casos: `apps/api/src/metricas/metricas.service.spec.ts` y `apps/api/src/rechazos/rechazos.service.spec.ts`.
- La configuración de Jest está en `apps/api/jest.config.js`.
- El `package.json` de la raíz no define un script de pruebas. El comando de prueba depende del paquete `apps/api`.

Lo que se verifica al ejecutar el sistema en un entorno real está en [estado real](../verdad/estado-real.md).

## Comandos de uso frecuente

| Tarea | Comando |
|---|---|
| Bajar el stack de Docker | `pnpm mero:down` |
| Ver logs de la API en contenedor | `pnpm mero:logs:api` |
| Ver logs de la web en contenedor | `pnpm mero:logs:web` |
| Generar el cliente de Prisma | `pnpm db:generate` |
| Crear una migración nueva | `pnpm db:migrate` |
| Respaldar PostgreSQL | `pnpm mero:backup` |
| Restaurar un respaldo | `pnpm mero:restore` (ver `scripts/restore_pg.sh`) |

Los respaldos quedan en `infra/docker/backups/` y se retienen 30 días (`README.md:Backups`, `scripts/backup_pg.sh`).

## Variables de VITA y correo

- Las variables `VITA_DB_HOST`, `VITA_DB_PORT`, `VITA_DB_USER`, `VITA_DB_PASSWORD` y `VITA_DB_NAME` conectan con la base de VITA. La sincronización de empleados las usa (`componentes/empleados-y-sincronizacion-con-vita.md`).
- La sincronización corre cada 5 minutos (`apps/api/src/empleados/vita-sync.service.ts:79`, [tareas](../referencia/tareas.md)).
- Para enviar códigos QR por correo, `MAIL_PROVIDER` elige entre SMTP y Microsoft Graph (`referencia/configuracion.md`). El uso de ambos proveedores está en `README.md:Solución de problemas`.

## Problemas frecuentes

| Síntoma | Causa y resolución según el repositorio |
|---|---|
| `network erp_erp_network declared as external, but could not be found` | La red externa no existe. Crearla con `docker network create erp_erp_network` (`Makefile:network-init`). |
| `Environment variable not found: DATABASE_URL` al correr Prisma | Ejecutar Prisma desde la raíz con los scripts de `pnpm` (`README.md:Solución de problemas`). |
| La API no arranca o el healthcheck falla | Revisar errores de conexión o migraciones con `pnpm mero:logs:api` (`infra/docker/docker-compose.yml:api`). |
| `pnpm db:seed` falla con clave duplicada | El seed usa upsert. Revisar los datos con Prisma Studio (`README.md:Solución de problemas`). |

## Límites y errores conocidos

- Las inconsistencias del código que afectan al uso están en [errores conocidos](../verdad/errores-conocidos.md).
- Los límites que el código impone al uso están en [limitaciones](../verdad/limitaciones.md).
- Lo que solo se confirma ejecutando el sistema está en [estado real](../verdad/estado-real.md).

## Enlaces del documento

- [Flujos](flujos.md)
- [Despliegue](despliegue.md)
- [Configuración](../referencia/configuracion.md)
- [Tareas programadas](../referencia/tareas.md)
