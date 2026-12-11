# Asignación de actividades por escaneo QR

**En pocas palabras.** Esta funcionalidad permite a un encargado asignar a un empleado una actividad, directa o indirecta, escaneando el código QR que el empleado lleva asociado. También permite cerrar las asignaciones activas. El panel web envía cada operación a la API, que identifica al empleado por su QR y registra como responsable al usuario que inició sesión.

## Qué hace

La funcionalidad permite al encargado asignar a un empleado una actividad directa (área, subárea y modelo) o una actividad indirecta. La asignación se inicia escaneando el código QR del empleado. El encargado también finaliza las asignaciones activas. La API identifica al empleado por su QR y registra como encargado al usuario del token JWT (`apps/api/src/asignaciones/asignaciones.controller.ts:25`).

El panel web usa la vista `encargado/asignar` (`apps/web/views/encargado/asignar.ejs`) y las rutas de `apps/web/routes/encargado.js`. Estas rutas llaman a la API REST con el token de sesión del usuario.

## Actores

- **ENCARGADO**: opera sobre su área. Las rutas del panel admiten este rol junto con ADMIN (`apps/web/routes/encargado.js:18`) y limitan el alcance a su área (`apps/web/routes/encargado.js:40`).
- **ADMIN**: opera sobre todas las áreas (`apps/web/routes/encargado.js:40`).
- **Usuario autenticado de la API**: consulta y registra asignaciones con token JWT. El controlador aplica el guard de autenticación a nivel de clase (`apps/api/src/asignaciones/asignaciones.controller.ts:18`).

Los roles del panel se describen en [producto/roles.md](../roles.md).

## Casos de uso

### CU-251 Asignar una actividad directa

- **Actor**: ENCARGADO (también ADMIN).
- **Objetivo**: asignar una actividad directa a un empleado escaneando su QR.
- **Flujo**:
  1. El encargado abre `GET /encargado/asignar` (`apps/web/routes/encargado.js:246`).
  2. Escanea el QR y envía área, subtarea y modelo a `POST /encargado/asignar/scan` (`apps/web/routes/encargado.js:304`).
  3. El panel sustituye el área por la del encargado y valida la subtarea (`apps/web/routes/encargado.js:331`).
  4. La API llama a `POST /asignaciones/scan` (`apps/api/src/asignaciones/asignaciones.controller.ts:23`) y `AsignacionesService.scan` resuelve el empleado y aplica las reglas de RN-256 a RN-258.
- **Resultado**: queda una asignación DIRECTA activa, o se devuelve la asignación activa existente sin cambios.

### CU-252 Asignar una actividad indirecta

- **Actor**: ENCARGADO (también ADMIN).
- **Objetivo**: asignar una actividad indirecta a un empleado escaneando su QR.
- **Flujo**:
  1. El panel envía la actividad a `POST /encargado/asignar/scan-indirecta` (`apps/web/routes/encargado.js:411`).
  2. La API llama a `POST /asignaciones/scan-indirecta` (`apps/api/src/asignaciones/asignaciones.controller.ts:29`).
  3. `AsignacionesService.scanIndirecta` valida la actividad y cierra la asignación activa del empleado (RN-259 y RN-260).
- **Resultado**: queda una asignación INDIRECTA activa, y las asignaciones activas previas del empleado quedan cerradas.

### CU-253 Finalizar una asignación

- **Actor**: ENCARGADO (también ADMIN).
- **Objetivo**: cerrar una asignación activa.
- **Flujo**:
  1. El panel envía `POST /encargado/asignar/:id/finalizar` (`apps/web/routes/encargado.js:439`). Con rol ENCARGADO, solo procesa asignaciones de su área (`apps/web/routes/encargado.js:446`).
  2. La API recibe `PATCH /asignaciones/:id/finalizar` (`apps/api/src/asignaciones/asignaciones.controller.ts:75`) y `AsignacionesService.finalizar` aplica RN-261 y RN-262.
- **Resultado**: la asignación queda con `activa=false`, `horaFin` y `duracionMinutos`. Si ya estaba inactiva, la API responde BadRequest.

### CU-254 Consultar asignaciones activas del día

- **Actor**: usuario autenticado.
- **Objetivo**: ver las asignaciones activas de hoy, opcionalmente de un área.
- **Flujo**: llama a `GET /asignaciones/activas` con token JWT y `areaId` opcional (`apps/api/src/asignaciones/asignaciones.controller.ts:38`). `AsignacionesService.findActivas` aplica RN-265.
- **Resultado**: listado de asignaciones activas de hoy, incluidas las INDIRECTA.

### CU-255 Consultar asignaciones de un empleado

- **Actor**: usuario autenticado.
- **Objetivo**: ver el historial de asignaciones de un empleado.
- **Flujo**: llama a `GET /asignaciones/empleado/:empleadoId` (`apps/api/src/asignaciones/asignaciones.controller.ts:56`). Aplica RN-268 y RN-270.
- **Resultado**: listado de asignaciones del empleado, ordenado por fecha y creación descendentes.

## Reglas de negocio

### Acceso y alcance

| ID | Regla | Evidencia |
|----|-------|-----------|
| RN-251 | Las rutas de asignación del panel admiten rol ADMIN o ENCARGADO. | `apps/web/routes/encargado.js:18`, `apps/web/routes/encargado.js:246` |
| RN-252 | El ENCARGADO opera solo sobre su área. El ADMIN opera sobre todas las áreas. | `apps/web/routes/encargado.js:40` |
| RN-253 | En el alta por escaneo desde el panel, el área del encargado sustituye a la enviada en el formulario. | `apps/web/routes/encargado.js:331` |
| RN-254 | En el alta por escaneo desde el panel, la subtarea debe existir y pertenecer al área. | `apps/web/routes/encargado.js:331` |
| RN-255 | El usuario que registra la asignación se toma del token JWT, no del cuerpo de la petición. Aplica al escaneo directo e indirecto. | `apps/api/src/asignaciones/asignaciones.controller.ts:25`, `apps/api/src/asignaciones/asignaciones.controller.ts:31` |
| RN-256 | Si el QR no corresponde a un empleado, la respuesta es NotFound. Si el empleado está inactivo, la respuesta es BadRequest. | `apps/api/src/asignaciones/asignaciones.service.ts:84` |
| RN-257 | Escanear con el mismo encargado, área, subárea y modelo devuelve la asignación activa sin modificarla. | `apps/api/src/asignaciones/asignaciones.service.ts:102`, `apps/api/src/asignaciones/asignaciones.service.ts:103` |
| RN-258 | Una asignación directa distinta cierra la activa previa con `horaFin` y `duracionMinutos`, y crea una DIRECTA activa. | `apps/api/src/asignaciones/asignaciones.service.ts:110`, `apps/api/src/asignaciones/asignaciones.service.ts:113` |

### Actividad indirecta y finalización

| ID | Regla | Evidencia |
|----|-------|-----------|
| RN-259 | La actividad indirecta debe existir y estar activa. Si no, la respuesta es NotFound. | `apps/api/src/asignaciones/asignaciones.service.ts:197` |
| RN-260 | Al asignar una indirecta se cierra cualquier asignación activa del empleado, sin distinguir tipo. Se crea una INDIRECTA con `subtareaId` y `modeloId` nulos. | `apps/api/src/asignaciones/asignaciones.service.ts:208` |
| RN-261 | Finalizar una asignación inactiva responde BadRequest. Si está activa, se fija `horaFin` actual y la duración en minutos. | `apps/api/src/asignaciones/asignaciones.service.ts:137` |
| RN-262 | Si la hora fin no es posterior a la hora de inicio, `duracionMinutos` vale 0. | `apps/api/src/asignaciones/asignaciones.service.ts:30` |
| RN-263 | La fecha se guarda como medianoche UTC del día calculado en America/Mexico_City (campo `@db.Date`). | `apps/api/src/asignaciones/asignaciones.service.ts:60` |

### Consultas

| ID | Regla | Evidencia |
|----|-------|-----------|
| RN-264 | En el panel, finalizar con rol ENCARGADO se limita a asignaciones de su área. | `apps/web/routes/encargado.js:446` |
| RN-265 | `findActivas` filtra `activa=true` y la fecha de hoy en America/Mexico_City. El filtro `areaId` es opcional. No filtra por tipo. | `apps/api/src/asignaciones/asignaciones.service.ts:152`, `apps/api/src/asignaciones/asignaciones.controller.ts:40` |
| RN-266 | `findHoy` filtra la fecha de hoy y el tipo DIRECTA. | `apps/api/src/asignaciones/asignaciones.service.ts:157` |
| RN-267 | En `/activas` y `/hoy`, si `areaId` no es numérico se ignora y el listado incluye todas las áreas. | `apps/api/src/asignaciones/asignaciones.controller.ts:40`, `apps/api/src/asignaciones/asignaciones.controller.ts:49` |
| RN-268 | `findByEmpleado` filtra por fecha solo si se envía el parámetro. Ordena por fecha descendente y luego por creación descendente. | `apps/api/src/asignaciones/asignaciones.service.ts:172` |
| RN-269 | El id de `/asignaciones/:id` y `/asignaciones/:id/finalizar` es entero (`ParseIntPipe`). | `apps/api/src/asignaciones/asignaciones.controller.ts:77` |
| RN-270 | El `empleadoId` de `/asignaciones/empleado/:empleadoId` es entero (`ParseIntPipe`). | `apps/api/src/asignaciones/asignaciones.controller.ts:58` |

### Validación de entrada

| ID | Regla | Evidencia |
|----|-------|-----------|
| RN-271 | `uuidQr` debe tener formato UUID (`IsUUID`). Los campos `areaId`, `subtareaId` y `modeloId` deben ser enteros (`IsInt`). | `apps/api/src/asignaciones/dto/scan-qr.dto.ts:4`, `apps/api/src/asignaciones/dto/scan-qr.dto.ts:7`, `apps/api/src/asignaciones/dto/scan-qr.dto.ts:10`, `apps/api/src/asignaciones/dto/scan-qr.dto.ts:13` |
| RN-272 | El cuerpo del escaneo se valida con los decoradores de class-validator declarados en `ScanQrDto`. | `apps/api/src/asignaciones/dto/scan-qr.dto.ts:1` |

## Dónde vive en cada capa

| Capa | Símbolo o archivo |
|------|-------------------|
| Vista | `apps/web/views/encargado/asignar.ejs` |
| Panel (rutas) | `apps/web/routes/encargado.js` (`scan`, `scan-unified`, `scan-indirecta`, `:id/finalizar`) |
| Controlador API | `apps/api/src/asignaciones/asignaciones.controller.ts` (`AsignacionesController.scan`, `scanIndirect`, `findActivas`, `finalizar`) |
| Validación | `apps/api/src/asignaciones/dto/scan-qr.dto.ts` (`ScanQrDto`) |
| Servicio | `apps/api/src/asignaciones/asignaciones.service.ts` (`AsignacionesService.scan`, `scanIndirecta`, `finalizar`, `findActivas`, `findHoy`, `findByEmpleado`) |
| Búsqueda de empleado | `EmpleadosService.findByQr` en `apps/api/src/empleados/empleados.service.ts` |
| Persistencia | `MeroAsignacion` en `apps/api/src/asignaciones/asignaciones.service.ts:119` |
| Tarea de limpieza | `apps/api/src/limpieza/limpieza.service.ts:36` también escribe `activa` y `horaFin` |

El contrato de cada módulo está en [componentes/asignaciones.md](../../componentes/asignaciones.md). Las rutas y sus roles están en [referencia/endpoints.md](../../referencia/endpoints.md). Los campos de la entidad están en [referencia/entidades.md](../../referencia/entidades.md).

## Límites

- Los datos de empleados, QR y actividades reales no se han verificado en un entorno en funcionamiento. Ver [verdad/estado-real.md](../../verdad/estado-real.md).
- El comportamiento ante escaneos simultáneos del mismo empleado no se ha comprobado en ejecución. Ver [verdad/estado-real.md](../../verdad/estado-real.md).
- El rendimiento de los listados con volumen real de datos no se ha medido. Ver [verdad/estado-real.md](../../verdad/estado-real.md).
- La fecha del panel se calcula en UTC, mientras que los horarios de captura usan CDMX. Esta diferencia se registra en [verdad/errores-conocidos.md](../../verdad/errores-conocidos.md).
- El calendario de captura que muestra el panel (domingo sin horario, sábado 08:00-13:00, lunes a viernes 08:00-20:00) se define en `apps/web/routes/encargado.js:75`.
- Las restricciones generales del sistema están en [verdad/limitaciones.md](../../verdad/limitaciones.md).
- Los pasos operativos del encargado están en [producto/manuales/encargado.md](../manuales/encargado.md).

## Relacionado

- [Gestión de empleados y códigos QR](gestion-de-empleados-y-codigos-qr.md): alta del empleado y su código QR.
- [Captura de producción y registro de rechazos](captura-de-produccion-y-registro-de-rechazos.md): captura que usa las asignaciones del día.
- [Componente de asignaciones](../../componentes/asignaciones.md).
- [Autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md): token JWT y roles.
