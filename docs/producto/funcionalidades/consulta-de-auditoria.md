# Consulta de auditoría

**En pocas palabras.** La consulta de auditoría permite al administrador revisar el registro de cambios que hace el sistema. Ese registro se llena solo: cada escritura exitosa de la API deja constancia de quién la hizo, qué acción fue, sobre qué tabla y con qué resultado. La pantalla de administración consume el endpoint de consulta, que acepta filtros por fecha, usuario y tabla, y solo está disponible para el rol ADMIN.

## Qué hace

La consulta de auditoría permite al usuario con rol ADMIN leer el registro de auditoría del sistema. El registro se alimenta de forma automática: un interceptor de la API registra las escrituras (POST, PATCH, PUT y DELETE) que terminan con éxito y que no pertenecen a las rutas excluidas (`apps/api/src/auditoria/auditoria.interceptor.ts:AuditoriaInterceptor`).

La consulta es de solo lectura. El endpoint `GET /auditoria` recibe filtros y los delega en `AuditoriaService.findAll` (`apps/api/src/auditoria/auditoria.controller.ts:21`). La pantalla de administración está en `apps/web/views/admin/auditoria.ejs`.

Los roles del sistema son ADMIN, ENCARGADO y CONSULTOR ([roles](../roles.md)). El endpoint de consulta solo acepta el rol ADMIN (`apps/api/src/auditoria/auditoria.controller.ts:8`, `apps/api/src/auditoria/auditoria.controller.ts:9`).

## Casos de uso

### CU-351 Consultar el registro de auditoría

- **Actor:** usuario con rol ADMIN.
- **Objetivo:** consultar el registro de auditoría con filtros.
- **Flujo:**
  1. La petición se autentica con JWT (`apps/api/src/auditoria/auditoria.controller.ts:8`).
  2. `RolesGuard` verifica el rol ADMIN (`apps/api/src/auditoria/auditoria.controller.ts:9`).
  3. El cliente envía `GET /auditoria` con los filtros `desde`, `hasta`, `usuarioId`, `tabla` y `limit` (`apps/api/src/auditoria/auditoria.controller.ts:13`).
  4. Si no llega `limit`, el controlador usa 100 (`apps/api/src/auditoria/auditoria.controller.ts:26`).
  5. El controlador reenvía los filtros a `AuditoriaService.findAll` (`apps/api/src/auditoria/auditoria.controller.ts:21`).
- **Resultado:** el endpoint devuelve el resultado de `AuditoriaService.findAll`. La consulta no crea ni modifica registros.

### CU-352 Registrar una escritura auditada

- **Actor:** usuario autenticado que ejecuta un POST, PATCH, PUT o DELETE.
- **Objetivo:** dejar constancia de la escritura en el registro.
- **Flujo:**
  1. El método es POST, PATCH, PUT o DELETE (`apps/api/src/auditoria/auditoria.interceptor.ts:31`).
  2. La URL no contiene un fragmento excluido (`apps/api/src/auditoria/auditoria.interceptor.ts:36`).
  3. `req.user` está presente (`apps/api/src/auditoria/auditoria.interceptor.ts:48`).
  4. El handler termina con éxito (`apps/api/src/auditoria/auditoria.interceptor.ts:47`).
  5. Se llama a `AuditoriaService.log` con usuario, acción, tabla, id, respuesta e IP (`apps/api/src/auditoria/auditoria.interceptor.ts:63`).
- **Resultado:** se crea un registro. Si la escritura del registro falla, el error se descarta y la respuesta al cliente no cambia (`apps/api/src/auditoria/auditoria.interceptor.ts:69`).

### CU-353 Escribir en una ruta excluida

- **Actor:** usuario autenticado que envía un POST, PATCH, PUT o DELETE a una URL con un fragmento excluido.
- **Objetivo:** ejecutar una operación sin registro de auditoría.
- **Flujo:**
  1. La URL contiene '/auth/', '/metricas/stream', '/capturas' o '/asignaciones' (`apps/api/src/auditoria/auditoria.interceptor.ts:36`).
  2. El interceptor deja pasar la petición sin llamar a `log`.
- **Resultado:** la escritura se ejecuta sin registro.

### CU-354 Leer sin registro

- **Actor:** usuario autenticado que envía GET u otro método distinto de POST, PATCH, PUT y DELETE.
- **Objetivo:** realizar una lectura.
- **Flujo:** el interceptor no evalúa la petición para registro (`apps/api/src/auditoria/auditoria.interceptor.ts:31`).
- **Resultado:** la petición no genera registro de auditoría.

### CU-355 Escritura que termina con error

- **Actor:** usuario autenticado cuyo POST, PATCH, PUT o DELETE lanza un error.
- **Objetivo:** ejecutar la operación con error.
- **Flujo:** el registro se hace dentro de `tap`, que solo se ejecuta cuando el handler responde con éxito (`apps/api/src/auditoria/auditoria.interceptor.ts:47`).
- **Resultado:** la petición con error no genera registro.

## Reglas de negocio

| ID | Regla | Cita |
|---|---|---|
| RN-351 | El endpoint de consulta exige autenticación JWT y rol ADMIN. La restricción se declara a nivel de clase y aplica a todos sus endpoints. | `apps/api/src/auditoria/auditoria.controller.ts:8`, `apps/api/src/auditoria/auditoria.controller.ts:9` |
| RN-352 | La consulta se expone como GET sobre la ruta base `auditoria`. | `apps/api/src/auditoria/auditoria.controller.ts:13` |
| RN-353 | Si no llega `limit`, se usa 100. El operador `??` solo sustituye null o undefined. | `apps/api/src/auditoria/auditoria.controller.ts:26` |
| RN-354 | Los filtros `desde`, `hasta`, `usuarioId` y `tabla` se reenvían al servicio sin transformación ni validación en el controlador. | `apps/api/src/auditoria/auditoria.controller.ts:21` |
| RN-355 | El interceptor registra solo POST, PATCH, PUT y DELETE. | `apps/api/src/auditoria/auditoria.interceptor.ts:31` |
| RN-356 | Se omiten las URLs que contienen '/auth/', '/metricas/stream', '/capturas' o '/asignaciones'. La coincidencia es por subcadena sobre la URL completa, con su query string. | `apps/api/src/auditoria/auditoria.interceptor.ts:36` |
| RN-357 | Solo se registra si la petición lleva usuario en `req.user`. | `apps/api/src/auditoria/auditoria.interceptor.ts:48` |
| RN-358 | El registro ocurre solo cuando el handler termina con éxito. | `apps/api/src/auditoria/auditoria.interceptor.ts:47` |
| RN-359 | La IP registrada es el primer valor de `x-forwarded-for`. Si no existe, se usa la dirección remota del socket. Si tampoco existe, se usa 'unknown'. | `apps/api/src/auditoria/auditoria.interceptor.ts:42` |
| RN-360 | La tabla se forma como 'mero_' más el segundo segmento de la ruta tras '/api/'. Si la ruta tiene un solo segmento, se usa el primero. | `apps/api/src/auditoria/auditoria.interceptor.ts:54` |
| RN-361 | `registroId` toma el campo `id` de la respuesta. Si no existe o es nulo, vale 0. | `apps/api/src/auditoria/auditoria.interceptor.ts:58` |
| RN-362 | El registro guarda la acción como el método HTTP y los datos posteriores como la respuesta completa. | `apps/api/src/auditoria/auditoria.interceptor.ts:63` |
| RN-363 | Los errores de `AuditoriaService.log` se capturan y no afectan la respuesta al cliente. | `apps/api/src/auditoria/auditoria.interceptor.ts:69` |

## Dónde vive en cada capa

| Capa | Símbolo o archivo |
|---|---|
| Pantalla de administración | `apps/web/views/admin/auditoria.ejs` |
| Endpoint GET con guards | `apps/api/src/auditoria/auditoria.controller.ts:AuditoriaController` (ruta `auditoria`, línea 13) |
| Interceptor de escrituras | `apps/api/src/auditoria/auditoria.interceptor.ts:AuditoriaInterceptor` |
| Servicio de consulta | `apps/api/src/auditoria/auditoria.service.ts:findAll` |
| Servicio de escritura | `apps/api/src/auditoria/auditoria.service.ts:log` |
| Tabla de registro | Campo `tabla` del registro, formado en `apps/api/src/auditoria/auditoria.interceptor.ts:54` |

El detalle del módulo está en [auditoría (componente)](../../componentes/auditoria.md). La lista de endpoints está en [endpoints](../../referencia/endpoints.md).

## Límites

- El valor por defecto de `limit` es 100. El controlador no fija un máximo para `limit` y reenvía el valor recibido al servicio (`apps/api/src/auditoria/auditoria.controller.ts:26`).
- El interceptor registra cuatro métodos HTTP: POST, PATCH, PUT y DELETE (`apps/api/src/auditoria/auditoria.interceptor.ts:31`).
- Cuatro fragmentos de URL quedan fuera del registro (`apps/api/src/auditoria/auditoria.interceptor.ts:36`).
- `usuarioId` y `limit` se tipan como number. Los query params llegan como texto y el controlador no los convierte (`apps/api/src/auditoria/auditoria.controller.ts:17`).
- La tabla sale de la forma de la URL, no de un nombre de entidad. El prefijo `mero_` es fijo (`apps/api/src/auditoria/auditoria.interceptor.ts:54`).
- Si la respuesta no trae `id`, `registroId` vale 0 (`apps/api/src/auditoria/auditoria.interceptor.ts:58`).
- Los errores de escritura del registro no llegan al cliente (`apps/api/src/auditoria/auditoria.interceptor.ts:69`).

Las inconsistencias del código se listan en [errores conocidos](../../verdad/errores-conocidos.md). Las limitaciones generales están en [limitaciones](../../verdad/limitaciones.md). El comportamiento con volúmenes altos, escrituras concurrentes y datos reales se describe en [estado real](../../verdad/estado-real.md).

## Seguridad

El acceso al registro usa el mecanismo común del sistema. La petición pasa por `JwtAuthGuard` para autenticarse y por `RolesGuard` con el rol ADMIN declarado con el decorador `Roles` (`apps/api/src/auditoria/auditoria.controller.ts:2`, `apps/api/src/auditoria/auditoria.controller.ts:3`, `apps/api/src/auditoria/auditoria.controller.ts:4`). El flujo de sesión y los roles están en [autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md) y en [roles](../roles.md).

## Relacionado

- [Roles](../roles.md)
- [Auditoría (componente)](../../componentes/auditoria.md)
- [Autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md)
- [Endpoints](../../referencia/endpoints.md)
- [Errores conocidos](../../verdad/errores-conocidos.md)
- [Estado real](../../verdad/estado-real.md)
