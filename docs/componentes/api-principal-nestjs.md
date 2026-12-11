# API principal (NestJS)

**En pocas palabras.** La API principal es el punto de entrada del backend del sistema. Arranca la aplicación y reúne en un módulo raíz los módulos de negocio, como autenticación, catálogos, empleados, asignaciones, capturas y métricas. El módulo raíz solo compone: cada dominio conserva sus propias reglas, y el módulo raíz configura la lectura del entorno, el registro de logs y las tareas programadas.

## Responsabilidad

La API principal es el punto de entrada del backend. Arranca la aplicación y compone los módulos de negocio desde un módulo raíz, `AppModule` (`apps/api/src/app.module.ts:AppModule`). El módulo raíz no contiene lógica de negocio. Cada dominio vive en su propio módulo, y las reglas de cada uno están en su documentación de componente o funcionalidad.

El arranque del proceso está en `apps/api/src/main.ts`.

## Módulos que compone

`AppModule` importa los siguientes módulos (`apps/api/src/app.module.ts:AppModule`):

| Módulo | Origen | Dónde se documenta |
|---|---|---|
| `ConfigModule.forRoot` | `@nestjs/config` | [referencia/configuracion.md](../referencia/configuracion.md) |
| `ScheduleModule.forRoot` | `@nestjs/schedule` | [referencia/tareas.md](../referencia/tareas.md) |
| `LoggerModule.forRoot` | `nestjs-pino` | Sección [Registro de logs](#registro-de-logs-según-node_env) de este documento |
| `PrismaModule` | `./prisma/prisma.module` | Sin documento propio en este plan. Su importación está en `apps/api/src/app.module.ts:AppModule`. |
| `AuthModule` | `./auth/auth.module` | [componentes/autenticacion-y-autorizacion.md](autenticacion-y-autorizacion.md) |
| `UsuariosModule` | `./usuarios/usuarios.module` | [producto/funcionalidades/administracion-de-usuarios.md](../producto/funcionalidades/administracion-de-usuarios.md) |
| `CatalogosModule` | `./catalogos/catalogos.module` | [componentes/catalogos.md](catalogos.md) |
| `EmpleadosModule` | `./empleados/empleados.module` | [componentes/empleados-y-sincronizacion-con-vita.md](empleados-y-sincronizacion-con-vita.md) |
| `AsignacionesModule` | `./asignaciones/asignaciones.module` | [componentes/asignaciones.md](asignaciones.md) |
| `CapturasModule` | `./capturas/capturas.module` | [componentes/capturas-y-rechazos.md](capturas-y-rechazos.md) |
| `MetricasModule` | `./metricas/metricas.module` | [producto/funcionalidades/tableros-de-metricas-y-consulta-historica.md](../producto/funcionalidades/tableros-de-metricas-y-consulta-historica.md) |
| `AuditoriaModule` | `./auditoria/auditoria.module` | [componentes/auditoria.md](auditoria.md) |
| `RechazosModule` | `./rechazos/rechazos.module` | [componentes/capturas-y-rechazos.md](capturas-y-rechazos.md) |
| `LimpiezaModule` | `./limpieza/limpieza.module` | [componentes/limpieza-programada.md](limpieza-programada.md) |

La variable `NODE_ENV` se lee en `apps/api/src/app.module.ts:AppModule` sin estar declarada en la configuración de entorno. Ver [verdad/errores-conocidos.md](../verdad/errores-conocidos.md).

## Entradas

- **Peticiones HTTP.** Los endpoints están en los módulos de dominio. Este componente no declara endpoints propios. El listado completo está en [referencia/endpoints.md](../referencia/endpoints.md).
- **Archivos de entorno.** `ConfigModule` carga `../../.env` (raíz del monorepo) y después `.env` local. Las rutas son relativas al directorio de ejecución `apps/api` (`apps/api/src/app.module.ts:22`).
- **Variable `NODE_ENV`.** Este componente la lee del entorno del proceso (`apps/api/src/app.module.ts:26`). Las 37 variables de entorno del sistema están en [referencia/configuracion.md](../referencia/configuracion.md).

## Salidas

- **Respuestas HTTP** de los módulos de dominio que componen la aplicación.
- **Registros de peticiones HTTP** emitidos con pino. Su nivel y formato dependen de `NODE_ENV`, como se describe más abajo.
- **Ejecución de tareas programadas.** `ScheduleModule.forRoot()` activa las tareas cron de la aplicación para los módulos que las declaren (`apps/api/src/app.module.ts:33`). Las tareas del sistema están en [referencia/tareas.md](../referencia/tareas.md).

## Registro de logs según NODE_ENV

El módulo de logs usa `NODE_ENV` del entorno real del proceso (`apps/api/src/app.module.ts:26`). Tiene dos comportamientos:

- **Fuera de producción** (`NODE_ENV` distinto de producción): el nivel de log es `warn`, por lo que los registros `info` no se emiten (`apps/api/src/app.module.ts:26`). Los registros se formatean con `pino-pretty` con colores (`apps/api/src/app.module.ts:28`).
- **Producción** (`NODE_ENV` igual a producción): el nivel de log es `info` (`apps/api/src/app.module.ts:26`). No hay transporte y los registros salen en JSON estándar (`apps/api/src/app.module.ts:28`).

`NODE_ENV` se evalúa al construir el decorador del módulo de logs. En ese momento los archivos `.env` todavía no se han cargado. Por eso solo cuenta el valor del entorno real del proceso y no el que aparezca en `.env`. Esta lectura aparece como inconsistencia en [verdad/errores-conocidos.md](../verdad/errores-conocidos.md).

## Configuración global

`ConfigModule` se declara con `isGlobal: true` (`apps/api/src/app.module.ts:20`). Por eso cualquier módulo lee la configuración sin importar `ConfigModule` de nuevo.

## Dependencias

- **Paquetes de infraestructura:** `@nestjs/config`, `@nestjs/schedule` y `nestjs-pino` (`apps/api/src/app.module.ts:AppModule`).
- **Módulos de dominio:** los listados en la tabla de este documento.
- **Base de datos:** `PrismaModule` expone el acceso a datos a los módulos de dominio. Su modelo está en [componentes/modelo-de-datos-prisma.md](modelo-de-datos-prisma.md).

## Dónde vive

- `apps/api/src/app.module.ts`: módulo raíz que compone la aplicación.
- `apps/api/src/main.ts`: entrada que arranca la aplicación.
- `apps/api/jest.config.js`: configuración de Jest para la API. Las pruebas de la API están en `apps/api/src/metricas/metricas.service.spec.ts` y `apps/api/src/rechazos/rechazos.service.spec.ts`, con 8 casos en total.
- Arranque local: [desarrollo/arrancar.md](../desarrollo/arrancar.md). Despliegue: [desarrollo/despliegue.md](../desarrollo/despliegue.md).

## Seguridad

`AuthModule` está registrado en `AppModule` (`apps/api/src/app.module.ts:AppModule`). El mecanismo de inicio de sesión, sesiones y control por rol está en [componentes/autenticacion-y-autorizacion.md](autenticacion-y-autorizacion.md). Los roles del sistema son ADMIN, ENCARGADO y CONSULTOR, según [producto/roles.md](../producto/roles.md).

## Límites

- El módulo raíz no contiene reglas de negocio. Las reglas viven en los módulos de dominio y en [producto/funcionalidades](../producto/funcionalidades/inicio-y-cierre-de-sesion.md).
- Este componente no declara endpoints ni roles. Cada módulo de dominio declara los suyos.
- La configuración global queda disponible en todos los módulos, por lo que cualquier módulo puede leer las variables de entorno cargadas.
- El nivel de log depende solo de `NODE_ENV` del proceso, no de lo que declaren los archivos `.env`.
- Los límites generales del sistema están en [verdad/limitaciones.md](../verdad/limitaciones.md).

## Relacionado

- [arquitectura/contenedores.md](../arquitectura/contenedores.md): dónde se ejecuta la API.
- [componentes/aplicacion-web-express-y-ejs.md](aplicacion-web-express-y-ejs.md): la interfaz web que consume la API.
