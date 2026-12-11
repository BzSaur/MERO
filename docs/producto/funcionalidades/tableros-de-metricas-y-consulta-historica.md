# Tableros de métricas y consulta histórica

**En pocas palabras.** Esta funcionalidad muestra indicadores de producción en tableros para consultores, administradores y encargados, y permite revisar el histórico de métricas filtrándolo por fechas, área, subtarea o modelo. Los cálculos se hacen en el backend, y la aplicación web solo consulta esos datos y los presenta. Así, los tableros funcionan como la capa visual sobre las métricas que el sistema expone por la API.

## Qué hace

Esta funcionalidad muestra indicadores de producción en tres tableros y permite revisar el histórico de métricas con filtros.

- **Panel de consultor** (`/consultor`): muestra las métricas por hora del día actual, las asignaciones activas y las áreas. Lo atiende `apps/web/routes/consultor.js:GET /consultor` y renderiza la vista `apps/web/views/consultor/dashboard.ejs`.
- **Histórico de consultor** (`/consultor/historico`): muestra las métricas de un rango de fechas, con filtros por área, subtarea y modelo. Lo atiende `apps/web/routes/consultor.js:GET /consultor/historico` y renderiza la vista `apps/web/views/consultor/historico.ejs`.
- **Tableros de administrador y encargado**: las vistas `apps/web/views/admin/dashboard.ejs` y `apps/web/views/encargado/dashboard.ejs` muestran indicadores por hora, por día e históricos. El alcance de cada rol está en el [manual de administrador](../manuales/admin.md) y el [manual de encargado](../manuales/encargado.md).

La API expone las consultas de métricas en `/metricas/hora`, `/metricas/dia`, `/metricas/historico` y `/metricas/stream` (SSE). Las rutas de métricas de la API exigen un JWT. Los parámetros y respuestas de cada ruta están en la [referencia de endpoints](../../referencia/endpoints.md).

Las métricas se calculan en el backend. La aplicación web no escribe en ninguna entidad: el router de consultor reenvía el token de sesión al backend y renderiza la respuesta (`apps/web/routes/consultor.js:12`).

## Roles y acceso

Las rutas web de consultor aceptan solo los roles ADMIN y CONSULTOR (`apps/web/routes/consultor.js:24`). Las rutas de la API de métricas exigen un JWT válido y el controlador no filtra por rol (`apps/api/src/metricas/metricas.controller.ts:14`).

| Rol | Acceso a las rutas de consultor | Acceso a métricas en la API |
|---|---|---|
| ADMIN | Sí (`apps/web/routes/consultor.js:24`) | Sí, con JWT (`apps/api/src/metricas/metricas.controller.ts:14`) |
| CONSULTOR | Sí (`apps/web/routes/consultor.js:24`) | Sí, con JWT (`apps/api/src/metricas/metricas.controller.ts:14`) |
| ENCARGADO | No. Esta funcionalidad no define rutas de consultor para este rol (`apps/web/routes/consultor.js:24`) | Sí, con JWT, si usa las rutas de la API (`apps/api/src/metricas/metricas.controller.ts:14`) |

El detalle de cada rol está en [roles](../roles.md).

## Casos de uso

### CU-151 Revisar el panel de métricas del día

- **Actor:** CONSULTOR o ADMIN.
- **Objetivo:** ver las métricas del día actual.
- **Flujo:** el usuario solicita `GET /consultor`. `requireRole` valida el rol (`apps/web/routes/consultor.js:24`). El router calcula la fecha de hoy en America/Mexico_City (`apps/web/routes/consultor.js:29`). Consulta en paralelo `GET /metricas/hora`, `GET /asignaciones/activas` y `GET /catalogos/areas` (`apps/web/routes/consultor.js:33-35`). Renderiza `consultor/dashboard`.
- **Resultado:** el panel muestra las métricas por hora del día, las asignaciones activas y las áreas.

### CU-152 Consultar el histórico con filtros

- **Actor:** CONSULTOR o ADMIN.
- **Objetivo:** revisar métricas de un rango de fechas, opcionalmente filtradas.
- **Flujo:** el usuario solicita `GET /consultor/historico` con `desde`, `hasta` y filtros opcionales. `requireRole` valida el rol (`apps/web/routes/consultor.js:49`). El router resuelve las fechas por defecto y agrega los filtros que llegaron (`apps/web/routes/consultor.js:55-60`). Consulta en paralelo `GET /metricas/historico`, `GET /catalogos/areas`, `GET /catalogos/subtareas` y `GET /catalogos/modelos` (`apps/web/routes/consultor.js:65-68`). Renderiza `consultor/historico` con los filtros resueltos (`apps/web/routes/consultor.js:77`).
- **Resultado:** se muestra el histórico filtrado y los catálogos para elegir los filtros.

### CU-153 Obtener métricas por hora desde la API

- **Actor:** usuario autenticado.
- **Objetivo:** obtener las métricas por hora de una fecha.
- **Flujo:** el cliente envía `GET /metricas/hora` con `fecha`, `areaId` opcional y el token de sesión. `JwtAuthGuard` valida el token (`apps/api/src/auth/guards/jwt-auth.guard.ts:JwtAuthGuard`). El controlador delega en `MetricasService.getMetricasHora` sin transformar los parámetros (`apps/api/src/metricas/metricas.controller.ts:27`).
- **Resultado:** la API devuelve las métricas calculadas por el servicio.

### CU-154 Recibir métricas en tiempo real

- **Actor:** usuario autenticado.
- **Objetivo:** recibir eventos de métricas mientras la conexión está abierta.
- **Flujo:** el cliente abre `GET /metricas/stream` sin parámetros. `JwtAuthGuard` valida el token. El controlador devuelve el Observable de `MetricasSseService.getStream` como flujo SSE (`apps/api/src/metricas/metricas.controller.ts:54`).
- **Resultado:** el cliente recibe un flujo SSE de eventos de métricas.

## Reglas

| ID | Regla | Evidencia |
|---|---|---|
| RN-151 | Las rutas de la sección consultor aceptan solo los roles ADMIN o CONSULTOR. | `apps/web/routes/consultor.js:24`, `apps/web/routes/consultor.js:27`, `apps/web/routes/consultor.js:49` |
| RN-152 | El panel usa como fecha la fecha de hoy en America/Mexico_City, en formato YYYY-MM-DD. | `apps/web/routes/consultor.js:29`, `apps/web/routes/consultor.js:16` |
| RN-153 | El panel consulta en paralelo las métricas por hora de hoy, las asignaciones activas y el catálogo de áreas. | `apps/web/routes/consultor.js:33`, `apps/web/routes/consultor.js:34`, `apps/web/routes/consultor.js:35` |
| RN-154 | En el histórico, si falta `desde` o `hasta`, ese extremo toma la fecha de hoy. Cada extremo se resuelve por separado. | `apps/web/routes/consultor.js:55`, `apps/web/routes/consultor.js:56` |
| RN-155 | Los filtros `areaId`, `subtareaId` y `modeloId` se agregan a la consulta solo si llegan en la query string. | `apps/web/routes/consultor.js:58`, `apps/web/routes/consultor.js:60` |
| RN-156 | El histórico consulta en paralelo las métricas históricas y los catálogos de áreas, subtareas y modelos. | `apps/web/routes/consultor.js:65`, `apps/web/routes/consultor.js:66`, `apps/web/routes/consultor.js:67`, `apps/web/routes/consultor.js:68` |
| RN-157 | Un error de la consulta al backend en la sección consultor se pasa al manejador de errores de Express con `next(err)`. | `apps/web/routes/consultor.js:45`, `apps/web/routes/consultor.js:79` |
| RN-158 | Las rutas de métricas de la API (hora, día, histórico y stream) exigen JWT. El guard se aplica a nivel de clase. | `apps/api/src/metricas/metricas.controller.ts:14`, `apps/api/src/auth/guards/jwt-auth.guard.ts:JwtAuthGuard` |
| RN-159 | `/metricas/hora` y `/metricas/dia` reciben `fecha` y `areaId` opcional, y los pasan al servicio sin transformarlos. | `apps/api/src/metricas/metricas.controller.ts:22`, `apps/api/src/metricas/metricas.controller.ts:24`, `apps/api/src/metricas/metricas.controller.ts:27`, `apps/api/src/metricas/metricas.controller.ts:36` |
| RN-160 | `/metricas/historico` recibe `desde` y `hasta` como rango, y `areaId`, `subtareaId` y `modeloId` como filtros opcionales. Los pasa al servicio tal cual. | `apps/api/src/metricas/metricas.controller.ts:42`, `apps/api/src/metricas/metricas.controller.ts:44`, `apps/api/src/metricas/metricas.controller.ts:48` |
| RN-161 | El controlador de métricas no calcula ni guarda datos. El stream SSE no recibe parámetros. | `apps/api/src/metricas/metricas.controller.ts:54` |

## Dónde vive cada capa

| Capa | Símbolo o ruta |
|---|---|
| Vista de panel | `apps/web/views/consultor/dashboard.ejs` (renderizado por `apps/web/routes/consultor.js:GET /consultor`) |
| Vista de histórico | `apps/web/views/consultor/historico.ejs` (renderizado por `apps/web/routes/consultor.js:GET /consultor/historico`) |
| Ruta web | `apps/web/routes/consultor.js:GET /consultor` y `apps/web/routes/consultor.js:GET /consultor/historico` |
| Middleware web | `requireRole` en `apps/web/middleware/auth.js`, importado en `apps/web/routes/consultor.js` |
| Cliente HTTP hacia el backend | `apps/web/routes/consultor.js:12` (axios) |
| Guard del API | `JwtAuthGuard` en `apps/api/src/auth/guards/jwt-auth.guard.ts` |
| Controlador del API | `apps/api/src/metricas/metricas.controller.ts` |
| Servicio del API | `MetricasService` en `apps/api/src/metricas/metricas.service.ts` |
| Servicio SSE del API | `MetricasSseService.getStream` en `apps/api/src/metricas/metricas-sse.service.ts` |

La URL del backend se toma de la variable `API_URL`. Si falta, el router usa `http://mero-api:3000/api` (`apps/web/routes/consultor.js:9`). Ver [configuración](../../referencia/configuracion.md).

La autenticación del token y del rol se describe en [autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md). El router de la aplicación web se describe en [aplicación web Express y EJS](../../componentes/aplicacion-web-express-y-ejs.md).

## Límites

- El panel de consultor no permite elegir otra fecha. Usa el día actual en America/Mexico_City (`apps/web/routes/consultor.js:29`).
- Si el histórico no recibe `desde` ni `hasta`, el rango por defecto es un solo día, la fecha de hoy (`apps/web/routes/consultor.js:55-56`). Si solo llega `desde`, `hasta` toma la fecha de hoy (`apps/web/routes/consultor.js:56`).
- Los parámetros de fecha de `/metricas/hora`, `/metricas/dia` y `/metricas/historico` se tipan como string. El servicio recibe los valores tal como llegan (`apps/api/src/metricas/metricas.controller.ts:24`, `apps/api/src/metricas/metricas.controller.ts:42`).
- Los filtros `areaId`, `subtareaId` y `modeloId` se tipan como number en el controlador y se pasan al servicio sin conversión en esa capa (`apps/api/src/metricas/metricas.controller.ts:25`).
- El stream SSE no admite parámetros de filtrado (`apps/api/src/metricas/metricas.controller.ts:54`).
- El tiempo de respuesta, el comportamiento con varias conexiones SSE y los valores con datos reales se verifican solo al ejecutar el sistema. Ver [estado real](../../verdad/estado-real.md).
- Otras limitaciones del sistema están en [limitaciones](../../verdad/limitaciones.md). Las inconsistencias del código están en [errores conocidos](../../verdad/errores-conocidos.md).

## Documentos relacionados

- [Referencia de endpoints](../../referencia/endpoints.md)
- [Roles](../roles.md)
- [Manual de consultor](../manuales/consultor.md)
- [API principal (NestJS)](../../componentes/api-principal-nestjs.md)
