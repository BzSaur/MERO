# Mantenimiento de catálogos

**En pocas palabras.** Esta funcionalidad permite gestionar los catálogos que usan las demás partes del sistema: áreas, subtareas, modelos, estándares y actividades indirectas. Solo un administrador puede dar de alta, editar o dar de baja elementos, y el panel de administración reenvía cada operación a la API, que verifica el rol antes de escribir. Así, los catálogos quedan como la base de datos de referencia sobre la que se apoyan el resto de funcionalidades.

## Qué hace

Permite dar de alta, consultar, editar y dar de baja cinco catálogos que usan las demás funcionalidades: áreas, subtareas, modelos, estándares y actividades indirectas. Las escrituras las ejecuta solo el rol ADMIN (ver [roles](../roles.md)).

El panel de administración expone estos catálogos bajo `/admin/catalogos/...` (`apps/web/routes/admin.js:791` a `apps/web/routes/admin.js:1081`). La API los expone bajo `/catalogos/...` en cinco controladores de `apps/api/src/catalogos/`. Los endpoints completos están en [referencia/endpoints.md](../../referencia/endpoints.md).

El panel no escribe en la base de datos. Reenvía cada operación a la API con el token de sesión del usuario mediante `api()` (`apps/web/routes/admin.js:8`) y muestra o redirige según la respuesta.

## Casos de uso

### CU-001 Registrar un área

- **Actor:** rol ADMIN.
- **Objetivo:** agregar un área al catálogo.
- **Flujo:** el administrador abre `GET /admin/catalogos/areas` (`apps/web/routes/admin.js:791`) y envía `POST /admin/catalogos/areas` (`apps/web/routes/admin.js:800`). El panel llama a la API. El controlador recibe el cuerpo como `CreateAreaDto` (`apps/api/src/catalogos/areas.controller.ts:25`) y delega en `AreasService.create`.
- **Resultado:** el panel muestra o redirige según la respuesta de la API (`apps/web/routes/admin.js:800`).

### CU-002 Editar una actividad indirecta

- **Actor:** rol ADMIN.
- **Objetivo:** cambiar nombre, descripción o estado activo de una actividad indirecta.
- **Flujo:** el administrador envía `POST /admin/catalogos/actividades-indirectas/:id/editar` (`apps/web/routes/admin.js:1061`). El panel envía un `PATCH` a la API (`apps/web/routes/admin.js:1063`). El controlador exige el rol ADMIN y convierte el id a entero (`apps/api/src/catalogos/actividades-indirectas.controller.ts:52`, `apps/api/src/catalogos/actividades-indirectas.controller.ts:47`). Pasa `UpdateActividadIndirectaDto` a `ActividadesIndirectasService.update`.
- **Resultado:** la actividad se actualiza según `ActividadesIndirectasService.update`. La respuesta vuelve al panel.

### CU-003 Dar de baja una subtarea

- **Actor:** rol ADMIN.
- **Objetivo:** retirar una subtarea del catálogo.
- **Flujo:** el administrador envía `POST /admin/catalogos/subtareas/:id/eliminar` (`apps/web/routes/admin.js:901`). El panel reenvía la baja a `DELETE /catalogos/subtareas/:id`. El controlador exige el rol ADMIN y convierte el id a entero (`apps/api/src/catalogos/subtareas.controller.ts:47`) y delega en `SubtareasService.remove`.
- **Resultado:** la operación se ejecuta en `SubtareasService.remove`. El tipo de baja se describe en [componentes/catalogos.md](../../componentes/catalogos.md).

### CU-004 Alta masiva y edición de estándares

- **Actor:** rol ADMIN.
- **Objetivo:** registrar o actualizar piezas por hora y fecha de vigencia de los estándares.
- **Flujo:** el panel envía el alta masiva a la API (`apps/web/routes/admin.js:995`) y la edición mediante `POST /admin/catalogos/estandares/:id/editar`, que llega a un `PATCH` (`apps/web/routes/admin.js:1010`, `apps/web/routes/admin.js:1012`). La API expone `POST /catalogos/estandares/bulk`, que delega en `EstandaresService.bulkUpsert` (`apps/api/src/catalogos/estandares.controller.ts:32`), y `PATCH /catalogos/estandares/:id`, que delega en `EstandaresService.update` (`apps/api/src/catalogos/estandares.controller.ts:56`).
- **Resultado:** los estándares se crean o actualizan según los servicios de estándares.

### CU-005 Consultar la versión vigente de un estándar

- **Actor:** usuario autenticado. El endpoint declara los guards de clase y no declara `@Roles` (`apps/api/src/catalogos/estandares.controller.ts:42`).
- **Objetivo:** obtener el estándar vigente para una subtarea y un modelo.
- **Flujo:** el cliente envía `GET /catalogos/estandares/vigente` con `subtareaId` y `modeloId` (`apps/api/src/catalogos/estandares.controller.ts:44`). `ParseIntPipe` convierte ambos parámetros a enteros. Después se delega en `EstandaresService.findVigente`.
- **Resultado:** devuelve la versión vigente. Si falta un parámetro o no es entero, la petición se rechaza antes de llegar al servicio.

### CU-006 Reasignar áreas a subtareas desde el panel

- **Actor:** rol ADMIN.
- **Objetivo:** cambiar el área de un conjunto de subtareas.
- **Flujo:** el panel envía una llamada `PATCH` a `/catalogos/subtareas/:id` por cada subtarea (`apps/web/routes/admin.js:400`). Cada llamada se envía por separado.
- **Resultado:** el panel muestra mensaje de éxito al terminar el conjunto (`apps/web/routes/admin.js:402`). Ver RN-009.

## Reglas

| ID | Regla | Evidencia |
|---|---|---|
| RN-001 | Todas las rutas del panel de administración, incluidas las de catálogos, exigen el rol ADMIN mediante `requireRole` aplicado a todo el router. | `apps/web/routes/admin.js:266` |
| RN-002 | En la API, el alta, la edición y la baja de áreas declaran `@Roles` con el rol ADMIN. | `apps/api/src/catalogos/areas.controller.ts:25`, `apps/api/src/catalogos/areas.controller.ts:41`, `apps/api/src/catalogos/areas.controller.ts:47` |
| RN-003 | En la API, las escrituras de subtareas, modelos, estándares y actividades indirectas declaran `@Roles` con el rol ADMIN. | `apps/api/src/catalogos/subtareas.controller.ts:25`, `apps/api/src/catalogos/modelos.controller.ts:25`, `apps/api/src/catalogos/estandares.controller.ts:26`, `apps/api/src/catalogos/actividades-indirectas.controller.ts:29` |
| RN-004 | Los identificadores de ruta de los catálogos se convierten a entero con `ParseIntPipe` antes de llegar al servicio. | `apps/api/src/catalogos/areas.controller.ts:36`, `apps/api/src/catalogos/modelos.controller.ts:36`, `apps/api/src/catalogos/subtareas.controller.ts:36`, `apps/api/src/catalogos/estandares.controller.ts:51`, `apps/api/src/catalogos/actividades-indirectas.controller.ts:47` |
| RN-005 | La búsqueda de la versión vigente exige `subtareaId` y `modeloId` como enteros. | `apps/api/src/catalogos/estandares.controller.ts:44` |
| RN-006 | El listado de actividades indirectas que incluye las inactivas declara `@Roles` con el rol ADMIN. El listado de activas no declara rol. | `apps/api/src/catalogos/actividades-indirectas.controller.ts:41`, `apps/api/src/catalogos/actividades-indirectas.controller.ts:35` |
| RN-007 | El autor de la creación de una actividad indirecta se toma de `req.user.id` y se pasa al servicio junto con el DTO. | `apps/api/src/catalogos/actividades-indirectas.controller.ts:31` |
| RN-008 | En el panel, el alta, la edición y la baja de actividades indirectas se envían a la API con `POST` y `PATCH`. | `apps/web/routes/admin.js:1049`, `apps/web/routes/admin.js:1063` |
| RN-009 | En el panel, la reasignación de áreas a subtareas envía una llamada por subtarea. Los errores de cada llamada se descartan y el panel muestra mensaje de éxito. | `apps/web/routes/admin.js:400`, `apps/web/routes/admin.js:402` |
| RN-010 | En el panel, el alta masiva y la edición de estándares escriben `piezasPorHora` y `vigenteDesde` mediante la API. | `apps/web/routes/admin.js:995`, `apps/web/routes/admin.js:1012` |
| RN-011 | Los cinco controladores aplican `JwtAuthGuard` y `RolesGuard` a nivel de clase. Las escrituras añaden `@Roles` por método; las lecturas usan solo los guards de clase. | `apps/api/src/catalogos/areas.controller.ts:20`, `apps/api/src/catalogos/areas.controller.ts:31`, `apps/api/src/catalogos/subtareas.controller.ts:20`, `apps/api/src/catalogos/subtareas.controller.ts:30`, `apps/api/src/catalogos/modelos.controller.ts:20`, `apps/api/src/catalogos/modelos.controller.ts:31`, `apps/api/src/catalogos/estandares.controller.ts:21`, `apps/api/src/catalogos/estandares.controller.ts:37`, `apps/api/src/catalogos/actividades-indirectas.controller.ts:24`, `apps/api/src/catalogos/actividades-indirectas.controller.ts:35` |

El mecanismo de los guards y de los roles está en [componentes/autenticacion-y-autorizacion.md](../../componentes/autenticacion-y-autorizacion.md).

## Dónde vive en cada capa

| Capa | Dónde |
|---|---|
| Vistas del panel | `apps/web/views/admin/catalogos/areas.ejs`, `apps/web/views/admin/catalogos/subtareas.ejs`, `apps/web/views/admin/catalogos/modelos.ejs`, `apps/web/views/admin/catalogos/estandares.ejs`, `apps/web/views/admin/catalogos/actividades-indirectas.ejs` |
| Router web (formularios y reenvío a la API) | `apps/web/routes/admin.js` (`requireRole`, `api()` en la línea 8, rutas de la línea 791 a la 1081) |
| Controladores HTTP de la API | `apps/api/src/catalogos/areas.controller.ts`, `apps/api/src/catalogos/subtareas.controller.ts`, `apps/api/src/catalogos/modelos.controller.ts`, `apps/api/src/catalogos/estandares.controller.ts`, `apps/api/src/catalogos/actividades-indirectas.controller.ts` |
| Guards y decorador de rol | `apps/api/src/auth/guards/jwt-auth.guard.ts` (`JwtAuthGuard`), `apps/api/src/auth/guards/roles.guard.ts` (`RolesGuard`), `apps/api/src/auth/decorators/roles.decorator.ts` (`Roles`) |
| Servicios de catálogo | `apps/api/src/catalogos/areas.service.ts` (`AreasService`), `apps/api/src/catalogos/subtareas.service.ts` (`SubtareasService`), `apps/api/src/catalogos/modelos.service.ts` (`ModelosService`), `apps/api/src/catalogos/estandares.service.ts` (`EstandaresService`), `apps/api/src/catalogos/actividades-indirectas.service.ts` (`ActividadesIndirectasService`) |
| Persistencia | Dentro de los servicios anteriores. Ver [componentes/modelo-de-datos-prisma.md](../../componentes/modelo-de-datos-prisma.md). |
| Tareas programadas | Ninguna para esta funcionalidad. Ver [referencia/tareas.md](../../referencia/tareas.md). |

Los contratos de cada módulo están en [componentes/catalogos.md](../../componentes/catalogos.md).

## Límites

- Solo el rol ADMIN escribe en los catálogos, desde el panel (RN-001, RN-008, RN-010) y desde la API (RN-002, RN-003).
- Los identificadores de ruta son enteros. Un valor no numérico se rechaza antes del servicio (RN-004).
- La búsqueda de la versión vigente requiere `subtareaId` y `modeloId` enteros (RN-005).
- El listado de actividades indirectas con inactivas es exclusivo del rol ADMIN (RN-006).
- Las rutas de lectura de los controladores aplican los guards de clase `JwtAuthGuard` y `RolesGuard` (RN-011).
- La reasignación de áreas del panel envía una llamada por subtarea y muestra éxito al terminar (RN-009).
- El cuerpo de alta y edición se tipa con los DTO de cada catálogo. Las reglas de validación de esos cuerpos se describen en [componentes/catalogos.md](../../componentes/catalogos.md).
- Las inconsistencias conocidas del sistema están en [verdad/errores-conocidos.md](../../verdad/errores-conocidos.md).
- Las restricciones generales del sistema están en [verdad/limitaciones.md](../../verdad/limitaciones.md). El comportamiento que exige ejecutar el sistema (bajas sobre datos reales, concurrencia, volumen) está en [verdad/estado-real.md](../../verdad/estado-real.md).
