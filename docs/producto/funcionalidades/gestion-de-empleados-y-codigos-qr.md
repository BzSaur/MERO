# Gestión de empleados y códigos QR

**En pocas palabras.** Esta funcionalidad permite al administrador gestionar los empleados registrados y sus códigos QR desde el panel web. Desde ahí puede consultar el listado y el detalle, descargar el QR de cada empleado, imprimir hojas con varios QR y enviarlos por correo. También puede sincronizar los empleados desde VITA, y una tarea programada repite esa sincronización cada cinco minutos. La web no escribe en la base de datos: reenvía cada operación a la API, que es la que accede a los datos y a VITA.

## Qué hace

Esta funcionalidad permite al administrador:

- Consultar el listado y el detalle de cada empleado.
- Descargar la imagen PNG del código QR de un empleado.
- Imprimir hojas con los QR de varios empleados, en HTML o PDF.
- Enviar el QR por correo.
- Sincronizar los empleados desde VITA.

Los empleados se guardan en la tabla MeroEmpleado de MERO. Ver [entidades](../../referencia/entidades.md). La aplicación web no escribe en la base de datos. Reenvía cada operación a la API con el token de sesión del usuario (`apps/web/routes/admin.js:8`, `api()`) y muestra o redirige según la respuesta.

## Acceso y mecanismo

- **Panel web.** Todas las rutas del router de administración piden el rol ADMIN. El rol se exige con `requireRole('ADMIN')`, aplicado al router completo (`apps/web/routes/admin.js:266`). Ver [roles](../roles.md).
- **API.** Todos los endpoints del controlador de empleados piden autenticación JWT mediante el guard de clase `JwtAuthGuard` (`apps/api/src/empleados/empleados.controller.ts:17`). El guard se define en `apps/api/src/auth/guards/jwt-auth.guard.ts`.
- **Sesión.** El inicio de sesión y la emisión del token se describen en [autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md).

La web reenvía cada operación a la API con el token de sesión del usuario. Los endpoints de la API y de la web se listan en [endpoints](../../referencia/endpoints.md).

## Casos de uso

### CU-051 Consultar el listado y el detalle de un empleado

- **Actor:** ADMIN.
- **Objetivo:** ver los empleados y el detalle de uno de ellos.
- **Flujo:**
  1. `GET /admin/empleados` lista los empleados (`apps/web/routes/admin.js:431`). La web pide `GET /empleados` a la API (`apps/web/routes/admin.js:433`), que responde en `apps/api/src/empleados/empleados.controller.ts:24`.
  2. `GET /admin/empleados/:id(\d+)` muestra el detalle (`apps/web/routes/admin.js:440`). La web pide `GET /empleados/:id` (`apps/api/src/empleados/empleados.controller.ts:29`).
  3. En el detalle se excluyen las asignaciones de tipo INDIRECTA. El neto por captura es la cantidad menos los rechazos, sin bajar de cero. La tasa de rechazo es rechazos entre piezas por 100 (`apps/web/routes/admin.js:451`).
- **Resultado:** las pantallas `apps/web/views/admin/empleados/index.ejs` y `apps/web/views/admin/empleados/detalle.ejs` muestran los datos.

### CU-052 Descargar el PNG del QR de un empleado

- **Actor:** ADMIN.
- **Objetivo:** obtener el archivo PNG del código QR de un empleado.
- **Flujo:**
  1. `GET /admin/empleados/:id(\d+)/qr-descargar` (`apps/web/routes/admin.js:608`) pide `GET /empleados/:id/qr-image` a la API (`apps/web/routes/admin.js:617`).
  2. La API convierte el id a entero (`apps/api/src/empleados/empleados.controller.ts:30`) y genera la imagen (`apps/api/src/empleados/empleados.controller.ts:39`).
  3. La API responde el buffer con `image/png` mediante `res.send` (`apps/api/src/empleados/empleados.controller.ts:45`).
- **Resultado:** el navegador descarga el archivo PNG. Si no se obtiene el detalle del empleado, el nombre del archivo es `empleado_<id>_QR.png` (`apps/web/routes/admin.js:626`).

### CU-053 Imprimir hojas con los QR de varios empleados

- **Actor:** ADMIN.
- **Objetivo:** producir una hoja con los QR de los empleados elegidos.
- **Flujo:**
  1. `POST /admin/empleados/imprimir-qr-hoja` (`apps/web/routes/admin.js:745`) y su variante `GET` (`apps/web/routes/admin.js:746`) reciben los ids desde body o query.
  2. La ruta normaliza el tamaño y el formato de la hoja (`apps/web/routes/admin.js:644`).
  3. La ruta filtra los ids contra la lista devuelta por `GET /empleados` (`apps/web/routes/admin.js:661`).
  4. Por cada empleado pide su QR a la API y acumula los fallos en `fallidos`. Un fallo no detiene el resto (`apps/web/routes/admin.js:673`).
  5. La hoja se responde en HTML con la vista `apps/web/views/admin/empleados/print-sheet.ejs`, o en PDF mediante `pdfkit` (`apps/web/routes/admin.js:152`).
- **Resultado:** la hoja incluye los QR de los empleados válidos.

### CU-054 Sincronizar empleados desde VITA

- **Actor:** ADMIN.
- **Objetivo:** actualizar MeroEmpleado desde VITA y asegurar QR para los activos.
- **Flujo:**
  1. `POST /admin/empleados/sync` (`apps/web/routes/admin.js:748`) reenvía a `POST /empleados/sync` (`apps/web/routes/admin.js:750`).
  2. La API ejecuta `VitaSyncService.syncAll` contra VITA (`apps/api/src/empleados/empleados.controller.ts:51`).
  3. La API ejecuta `ensureQrsForActivos` (`apps/api/src/empleados/empleados.controller.ts:52`).
  4. La respuesta combina ambos resultados en un solo objeto (`apps/api/src/empleados/empleados.controller.ts:53`).
- **Resultado:** los empleados de MERO quedan actualizados desde VITA. La respuesta resume los dos bloques.

### CU-055 Enviar el QR por correo

- **Actor:** ADMIN.
- **Objetivo:** enviar el código QR a los empleados indicados.
- **Flujo:**
  1. `POST /admin/empleados/enviar-qr` (`apps/web/routes/admin.js:770`) reenvía a `POST /empleados/enviar-qr` (`apps/web/routes/admin.js:777`).
  2. La API toma `body.ids` como lista de destinatarios (`apps/api/src/empleados/empleados.controller.ts:63`) y ejecuta `EmpleadosService.enviarQr`.
- **Resultado:** se envía el QR a los destinatarios indicados. Si no viene `body.ids`, la lista de destinatarios es vacía.

### CU-056 Sincronización programada desde VITA

- **Actor:** el sistema, mediante una tarea programada.
- **Objetivo:** mantener MeroEmpleado alineado con VITA sin intervención.
- **Flujo:** el decorador `@Cron` con `CronExpression.EVERY_5_MINUTES` ejecuta la sincronización (`apps/api/src/empleados/vita-sync.service.ts:79`). El resultado de `syncAll` no se usa en la tarea programada (`apps/api/src/empleados/vita-sync.service.ts:173`).
- **Resultado:** MeroEmpleado se actualiza cada 5 minutos. Las tareas del sistema se listan en [tareas](../../referencia/tareas.md).

## Reglas

| ID | Regla | Evidencia |
|---|---|---|
| RN-051 | Todas las rutas del panel de empleados piden el rol ADMIN. | `apps/web/routes/admin.js:266` |
| RN-052 | Todos los endpoints del controlador de empleados piden JWT. | `apps/api/src/empleados/empleados.controller.ts:17` |
| RN-053 | Un empleado de VITA es activo cuando `ID_Estatus` vale 1. | `apps/api/src/empleados/vita-sync.service.ts:111`, `apps/api/src/empleados/vita-sync.service.ts:203` |
| RN-054 | En la sincronización completa, `activo` de MERO toma el estado de VITA. Los demás estatus quedan con `activo=false`. | `apps/api/src/empleados/vita-sync.service.ts:117` |
| RN-055 | El nombre de apellidos une apellido paterno y materno con un espacio. Omite los valores nulos. | `apps/api/src/empleados/vita-sync.service.ts:125` |
| RN-056 | El `uuidQr` se genera solo al crear el registro. Las sincronizaciones posteriores no lo cambian. | `apps/api/src/empleados/vita-sync.service.ts:123`, `apps/api/src/empleados/vita-sync.service.ts:131` |
| RN-057 | Un empleado de MERO con `activo=true` cuyo `idVita` no figura activo en VITA pasa a `activo=false`. | `apps/api/src/empleados/vita-sync.service.ts:156` |
| RN-058 | Si la consulta a VITA no devuelve filas, la sincronización completa termina sin desactivar empleados de MERO. | `apps/api/src/empleados/vita-sync.service.ts:104` |
| RN-059 | Si la consulta a VITA falla, devuelve una lista vacía. La sincronización no distingue ese caso de una tabla sin filas. Ver [errores conocidos](../../verdad/errores-conocidos.md). | `apps/api/src/empleados/vita-sync.service.ts:259` |
| RN-060 | Si la conexión inicial a VITA falla, se emite una advertencia y el pool queda creado. | `apps/api/src/empleados/vita-sync.service.ts:64` |
| RN-061 | Un error en un empleado de la sincronización se registra y suma a `errores`. No interrumpe el lote. | `apps/api/src/empleados/vita-sync.service.ts:142` |
| RN-062 | La sincronización individual por id devuelve null si el empleado no existe en VITA. | `apps/api/src/empleados/vita-sync.service.ts:197` |
| RN-063 | El `uuidQr` se genera con uuidv4. | `apps/api/src/empleados/vita-sync.service.ts:123` |
| RN-064 | El id de detalle y de imagen QR se convierte a entero en el controlador. El servicio recibe un número. | `apps/api/src/empleados/empleados.controller.ts:30` |
| RN-065 | La imagen QR sale con `Content-Type` `image/png` y se envía con `res.send`. | `apps/api/src/empleados/empleados.controller.ts:45` |
| RN-066 | La hoja de QR normaliza el tamaño a 2 o 2.5 pulgadas. Usa 2.5 solo si se pide 2.5 o más. | `apps/web/routes/admin.js:644` |
| RN-067 | La hoja de QR normaliza el formato a `pdf` o `html`. El valor por defecto es `html`. | `apps/web/routes/admin.js:644` |
| RN-068 | La hoja solo incluye empleados que aparecen en la lista devuelta por `/empleados`. Si ninguno coincide, se redirige con mensaje de error. | `apps/web/routes/admin.js:661` |
| RN-069 | Por cada empleado seleccionado se pide su QR. Los fallos se acumulan en `fallidos` y no detienen el lote. | `apps/web/routes/admin.js:673` |
| RN-070 | Si falta la dependencia de PDF, se lanza `PDF_EXPORT_DEPENDENCY_MISSING` y se redirige con aviso para usar la impresión HTML. | `apps/web/routes/admin.js:152` |
| RN-071 | La fecha de hoy del tablero y el nombre del PDF usan UTC. La hora de generación de la hoja usa America/Mexico_City. | `apps/web/routes/admin.js:271` |
| RN-072 | La respuesta de sincronización mezcla el resultado de `syncAll` con el de `ensureQrsForActivos` en un solo objeto. | `apps/api/src/empleados/empleados.controller.ts:53` |
| RN-073 | En el envío por correo, la ausencia de `body.ids` equivale a una lista vacía. | `apps/api/src/empleados/empleados.controller.ts:63` |

## Dónde vive cada capa

| Capa | Símbolo o archivo |
|---|---|
| Pantallas | `apps/web/views/admin/empleados/index.ejs`, `apps/web/views/admin/empleados/detalle.ejs`, `apps/web/views/admin/empleados/print-sheet.ejs` |
| Script de la pantalla de empleados | `apps/web/public/js/empleados.js` |
| Rutas web del panel | `apps/web/routes/admin.js` (rutas de empleados en las líneas 431 a 777) |
| Controlador HTTP de la API | `apps/api/src/empleados/empleados.controller.ts` (`EmpleadosController`) |
| Guard de autenticación | `apps/api/src/auth/guards/jwt-auth.guard.ts` (`JwtAuthGuard`) |
| Servicio de empleados | `EmpleadosService`, invocado desde `apps/api/src/empleados/empleados.controller.ts` |
| Sincronización con VITA | `apps/api/src/empleados/vita-sync.service.ts` (`VitaSyncService`, `syncAll`, `queryVitaEmpleados`) |
| Escritura en MERO | `MeroEmpleado` mediante Prisma, en `apps/api/src/empleados/vita-sync.service.ts` |
| Datos de prueba | `apps/api/src/seed-empleados-test.ts` escribe MeroEmpleado con datos de prueba |

Los campos que escribe la sincronización son `idVita`, `uuidQr`, `nombre`, `apellidos`, `idAreaVita` y `activo` (`apps/api/src/empleados/vita-sync.service.ts:120` a `apps/api/src/empleados/vita-sync.service.ts:223`). El modelo se describe en [modelo de datos Prisma](../../componentes/modelo-de-datos-prisma.md). El flujo de sincronización se describe en [empleados y sincronización con VITA](../../componentes/empleados-y-sincronizacion-con-vita.md).

## Límites

- La sincronización programada se ejecuta cada 5 minutos (`apps/api/src/empleados/vita-sync.service.ts:79`).
- La sincronización lee VITA mediante un pool de pg. La conexión usa las variables `VITA_DB_HOST`, `VITA_DB_PORT`, `VITA_DB_USER`, `VITA_DB_PASSWORD` y `VITA_DB_NAME`. Ver [configuración](../../referencia/configuracion.md).
- El tamaño de la hoja admite 2 o 2.5 pulgadas. El formato admite `pdf` o `html` (`apps/web/routes/admin.js:644`).
- La generación de PDF depende de la dependencia `pdfkit` (`apps/web/routes/admin.js:152`).
- La variable `API_URL` forma parte de la configuración del sistema. Ver [configuración](../../referencia/configuracion.md).
- Las restricciones generales del sistema se listan en [limitaciones](../../verdad/limitaciones.md). Las inconsistencias del código se listan en [errores conocidos](../../verdad/errores-conocidos.md).
- Lo que exige ejecutar el sistema, como tiempos de sincronización con volúmenes reales o la entrega de correos, está en [estado real](../../verdad/estado-real.md).

## Enlaces

- [Roles](../roles.md)
- [Endpoints](../../referencia/endpoints.md)
- [Entidades](../../referencia/entidades.md)
- [Empleados y sincronización con VITA](../../componentes/empleados-y-sincronizacion-con-vita.md)
- [Manual del administrador](../manuales/admin.md)
