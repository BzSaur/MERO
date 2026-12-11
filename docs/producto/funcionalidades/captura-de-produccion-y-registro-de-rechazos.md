# Captura de producción y registro de rechazos

**En pocas palabras.** El encargado registra la producción de cada asignación de actividades, es decir, cuántas unidades se capturan en un horario de trabajo, y puede anotar los rechazos ligados a cada captura. Estos registros se guardan a través de la API del sistema, a la que el panel web de encargado envía las peticiones con la sesión del usuario. Solo los roles de administrador y encargado pueden crear capturas y rechazos, y también pueden consultarlos por asignación o por captura.

## Qué hace

El encargado registra capturas de producción ligadas a una asignación. Registra también los rechazos asociados a una captura. La API expone además consultas de capturas por asignación y de rechazos por captura o por asignación.

Las capturas y los rechazos se crean en la API REST. El panel web de encargado actúa como cliente: reenvía las peticiones a la API con el token de sesión del usuario. Las asignaciones que se capturan se crean en [asignación de actividades por escaneo QR](asignacion-de-actividades-por-escaneo-qr.md).

Los roles con acceso son ADMIN y ENCARGADO. Véanse los roles en [roles](../roles.md). El rol CONSULTOR no pasa el control de acceso del router web ni el de la API para el alta.

## Casos de uso

### CU-301 Registrar una captura desde el formulario web

- **Actor:** ENCARGADO o ADMIN.
- **Objetivo:** registrar una captura de producción para una asignación.
- **Flujo:**
  1. El usuario abre `GET /encargado/captura` (`apps/web/routes/encargado.js:170`). El router calcula los slots del día y el slot anterior capturable (`apps/web/routes/encargado.js:75`, `apps/web/routes/encargado.js:90`).
  2. El usuario envía `POST /encargado/captura` (`apps/web/routes/encargado.js:225`).
  3. El router llama a `POST /capturas` de la API.
  4. La API crea la captura con el id del usuario autenticado (`apps/api/src/capturas/capturas.controller.ts:24`, `apps/api/src/capturas/capturas.controller.ts:26`).
- **Resultado:** se crea la captura. Ante una respuesta 409 de la API, el router ejecuta la misma rama en ambos casos del condicional (`apps/web/routes/encargado.js:234`, RN-311).

### CU-302 Registrar una captura por AJAX

- **Actor:** ENCARGADO o ADMIN.
- **Objetivo:** registrar una captura desde el panel sin recargar la vista.
- **Flujo:**
  1. El panel envía `POST /encargado/captura/ajax` (`apps/web/routes/encargado.js:488`).
  2. El router reenvía el cuerpo de la petición tal cual a `POST /capturas` de la API (`apps/web/routes/encargado.js:488`).
  3. La API asigna el autor desde la sesión (`apps/api/src/capturas/capturas.controller.ts:26`).
- **Resultado:** se crea la captura con el autor de la sesión.

### CU-303 Registrar un rechazo

- **Actor:** ENCARGADO o ADMIN.
- **Objetivo:** registrar un rechazo ligado a una captura.
- **Flujo:**
  1. El usuario envía `POST /encargado/rechazos` (`apps/web/routes/encargado.js:464`) o `POST /encargado/rechazos/ajax` (`apps/web/routes/encargado.js:499`).
  2. El router valida `capturaId` y `cantidad` como enteros distintos de cero, y recorta el motivo (`apps/web/routes/encargado.js:470`). Si el motivo queda vacío, no envía el rechazo (RN-309).
  3. El router llama a `POST /rechazos` de la API.
  4. La API pasa el id del usuario autenticado al servicio (`apps/api/src/rechazos/rechazos.controller.ts:26`).
- **Resultado:** se crea el rechazo ligado a la captura indicada, cuando se cumple la validación del router.

### CU-304 Consultar las capturas de una asignación

- **Actor:** usuario autenticado con acceso al panel de encargado.
- **Objetivo:** ver las capturas registradas para una asignación.
- **Flujo:**
  1. El panel pide `GET /capturas/asignacion/:id` a la API (`apps/web/routes/encargado.js:142`).
  2. El controlador convierte el id a entero con `ParseIntPipe` (`apps/api/src/capturas/capturas.controller.ts:31`).
  3. El controlador delega en `CapturasService.findByAsignacion` (`apps/api/src/capturas/capturas.service.ts`).
- **Resultado:** se devuelve la lista de capturas. Si la carga falla, el router guarda una lista vacía (`apps/web/routes/encargado.js:142`, RN-312).

### CU-305 Consultar los rechazos de una captura o de una asignación

- **Actor:** usuario autenticado que llama a la API.
- **Objetivo:** listar los rechazos por captura o por asignación.
- **Flujo:**
  1. La API recibe `GET /rechazos/captura/:capturaId` (`apps/api/src/rechazos/rechazos.controller.ts:29`) o `GET /rechazos/asignacion/:asignacionId` (`apps/api/src/rechazos/rechazos.controller.ts:34`).
  2. `ParseIntPipe` convierte el id a entero (`apps/api/src/rechazos/rechazos.controller.ts:30`, `apps/api/src/rechazos/rechazos.controller.ts:35`).
  3. El controlador delega en `RechazosService.findByCaptura` o `RechazosService.findByAsignacion` (`apps/api/src/rechazos/rechazos.controller.ts:31`).
- **Resultado:** se devuelve la lista de rechazos del recurso indicado.

La lista completa de rutas está en [endpoints](../../referencia/endpoints.md). El detalle de cada componente está en [capturas y rechazos](../../componentes/capturas-y-rechazos.md).

## Reglas

### RN-301 Alta de captura en la API

Solo los roles ADMIN y ENCARGADO pueden crear una captura. Lo declara `@Roles` en el método `create` (`apps/api/src/capturas/capturas.controller.ts:24`).

### RN-302 Acceso al router de encargado

Todas las rutas del router web de encargado exigen el rol ADMIN o ENCARGADO (`apps/web/routes/encargado.js:18`).

### RN-303 Alta de rechazo en la API

Solo los roles ADMIN y ENCARGADO pueden crear un rechazo (`apps/api/src/rechazos/rechazos.controller.ts:23`).

### RN-304 Autor tomado de la sesión

El autor de una captura o de un rechazo sale de `req.user.id`, no del cuerpo de la petición (`apps/api/src/capturas/capturas.controller.ts:26`, `apps/api/src/rechazos/rechazos.controller.ts:26`). El valor de `req.user` lo carga `JwtAuthGuard`, aplicado a nivel de clase en `apps/api/src/capturas/capturas.controller.ts:19`.

### RN-305 Identificadores enteros en consultas

Los identificadores de las consultas de capturas por asignación, de rechazos por captura y de rechazos por asignación se convierten a enteros con `ParseIntPipe` (`apps/api/src/capturas/capturas.controller.ts:31`, `apps/api/src/rechazos/rechazos.controller.ts:30`, `apps/api/src/rechazos/rechazos.controller.ts:35`).

### RN-306 Alcance por área

Un ENCARGADO con área asignada opera solo sobre su área. ADMIN ve todas las áreas (`apps/web/routes/encargado.js:40`). El dashboard y las listas de asignaciones se filtran por `areaId` cuando hay alcance (`apps/web/routes/encargado.js:113`). En el alta de asignación por escaneo, el `areaId` del encargado sustituye al enviado en el formulario (`apps/web/routes/encargado.js:331`). Finalizar una asignación respeta el mismo alcance (`apps/web/routes/encargado.js:446`).

### RN-307 Calendario de captura

El calendario de captura es el siguiente (`apps/web/routes/encargado.js:75`):

- Domingo: sin slots.
- Sábado: de 08:00 a 13:00.
- Lunes a viernes: de 08:00 a 20:00.

### RN-308 Slot capturable

El slot anterior capturable es el último slot válido menor a la hora actual. El slot de la hora actual también se ofrece si es válido (`apps/web/routes/encargado.js:90`, `apps/web/routes/encargado.js:92`). El router ofrece ese único slot, no todos los slots pendientes.

### RN-309 Validación de rechazos

Un rechazo requiere `capturaId` y `cantidad` enteros distintos de cero. El motivo se recorta. Si queda vacío, el rechazo no se envía (`apps/web/routes/encargado.js:470`).

### RN-310 Fecha del dashboard

La fecha del dashboard de captura se calcula en UTC (`apps/web/routes/encargado.js:109`). Los slots usan la hora de America/Mexico_City. Entre las 18:00 y las 24:00 en México, la fecha mostrada puede ser la del día siguiente.

### RN-311 Respuesta 409 al registrar una captura

Ante una respuesta 409 de la API, los dos ramos del condicional ejecutan la misma acción (`apps/web/routes/encargado.js:234`). El router no distingue el conflicto de slot de otros conflictos. Estas diferencias se listan en [errores conocidos](../../verdad/errores-conocidos.md).

### RN-312 Carga de capturas con error

Si la consulta de capturas de una asignación falla, el router guarda una lista vacía (`apps/web/routes/encargado.js:142`). Este comportamiento se lista en [errores conocidos](../../verdad/errores-conocidos.md).

### RN-313 Guards de la API en consultas

Los controladores `CapturasController` y `RechazosController` aplican `JwtAuthGuard` y `RolesGuard` a nivel de clase (`apps/api/src/capturas/capturas.controller.ts:19`, `apps/api/src/rechazos/rechazos.controller.ts:18`). Los roles de cada método se declaran con `@Roles`. El alta (POST) declara los roles ADMIN y ENCARGADO (`apps/api/src/capturas/capturas.controller.ts:24`, `apps/api/src/rechazos/rechazos.controller.ts:23`). Las consultas GET se describen en CU-304 y CU-305.

### RN-314 Mensajes de sesión

Tras cada alta desde el formulario, el router escribe un mensaje flash de sesión con el texto de éxito o de error (`apps/web/routes/encargado.js:225`).

## Dónde vive cada parte

| Capa | Símbolo o archivo |
|------|-------------------|
| Vista | Vista `encargado/captura` del panel de encargado |
| Router web, formulario y AJAX | `apps/web/routes/encargado.js:225` (POST /encargado/captura), `apps/web/routes/encargado.js:464` (rechazos) |
| API, controlador de capturas | `apps/api/src/capturas/capturas.controller.ts:CapturasController.create` y `findByAsignacion` |
| API, servicio de capturas | `apps/api/src/capturas/capturas.service.ts:CapturasService.create` y `CapturasService.findByAsignacion` |
| DTO de captura | `apps/api/src/capturas/dto/create-captura.dto.ts:CreateCapturaDto` |
| API, controlador de rechazos | `apps/api/src/rechazos/rechazos.controller.ts:RechazosController.create`, `findByCaptura` y `findByAsignacion` |
| API, servicio de rechazos | `apps/api/src/rechazos/rechazos.service.ts:RechazosService.create` |
| DTO de rechazo | `apps/api/src/rechazos/rechazos.service.ts:CreateRechazoDto` |

El detalle de cada componente está en [capturas y rechazos](../../componentes/capturas-y-rechazos.md). La lista de rutas está en [endpoints](../../referencia/endpoints.md). Las entidades están en [entidades](../../referencia/entidades.md).

## Límites

- **Calendario:** solo hay slots de lunes a sábado, en los horarios de RN-307.
- **Slot anterior:** el panel ofrece un único slot capturable, el de RN-308.
- **Cantidad de rechazo:** entero distinto de cero (RN-309).
- **Identificadores de consulta:** enteros. Otro valor se rechaza antes de llegar al servicio (RN-305).
- **Validación del cuerpo:** el controlador de capturas tipa el cuerpo como `CreateCapturaDto`. La validación del cuerpo depende de los decoradores del DTO o de un pipe global.
- **Fecha del dashboard:** se calcula en UTC (RN-310).

Las limitaciones generales del sistema están en [limitaciones](../../verdad/limitaciones.md). Las inconsistencias del código están en [errores conocidos](../../verdad/errores-conocidos.md). El comportamiento en ejecución, como la concurrencia de registros sobre una misma asignación, los tiempos de respuesta con volumen real y la fecha del panel entre las 18:00 y las 24:00 en México, se describe en [estado real](../../verdad/estado-real.md).

## Véase también

- [Asignación de actividades por escaneo QR](asignacion-de-actividades-por-escaneo-qr.md): crea las asignaciones sobre las que se captura.
- [Manual del encargado](../manuales/encargado.md): uso del panel.
- [Roles](../roles.md): permisos de cada rol.
