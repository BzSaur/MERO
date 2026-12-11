# Empleados y sincronización con VITA

**En pocas palabras.** Este componente administra los empleados que usa el sistema, su código QR de acceso y el envío de ese código por correo. Además, copia periódicamente los datos de empleados desde el ERP de recursos humanos, que solo se lee, hacia la tabla propia de empleados, marcando como inactivos a quienes ya no figuran como activos en origen. Con ello, la información de personal queda alineada con el sistema de recursos humanos sin que el sistema escriba de vuelta en él.

## Responsabilidad

Este componente expone los empleados de MERO, sus códigos QR y el envío del QR por correo. También copia datos de empleados desde la base de datos de VITA (ERP de recursos humanos) a la tabla `MeroEmpleado`.

La copia corre cada 5 minutos (`apps/api/src/empleados/vita-sync.service.ts:79`). También se dispara bajo demanda con `POST /empleados/sync` (`apps/api/src/empleados/empleados.controller.ts:49`).

La vista de usuario de estas funciones está en [Gestión de empleados y códigos QR](../producto/funcionalidades/gestion-de-empleados-y-codigos-qr.md).

## Dónde vive

- `apps/api/src/empleados/empleados.controller.ts`: controlador HTTP del recurso `empleados`.
- `apps/api/src/empleados/vita-sync.service.ts`: sincronización desde VITA y consultas directas a VITA.

El componente forma parte de la [API principal](api-principal-nestjs.md).

## Endpoints

| Método | Ruta | Cita |
|---|---|---|
| GET | `/empleados` | `apps/api/src/empleados/empleados.controller.ts:24` |
| GET | `/empleados/:id` | `apps/api/src/empleados/empleados.controller.ts:29` |
| GET | `/empleados/qr/:uuidQr` | `apps/api/src/empleados/empleados.controller.ts:34` |
| GET | `/empleados/:id/qr-image` | `apps/api/src/empleados/empleados.controller.ts:39` |
| POST | `/empleados/sync` | `apps/api/src/empleados/empleados.controller.ts:49` |
| POST | `/empleados/enviar-qr` | `apps/api/src/empleados/empleados.controller.ts:61` |

La lista completa de rutas del sistema está en [Endpoints](../referencia/endpoints.md).

Autenticación: el guard de clase `JwtAuthGuard` se aplica a todos los endpoints del controlador (`apps/api/src/empleados/empleados.controller.ts:17`). El flujo de inicio de sesión y de emisión del token está en [Autenticación y autorización](autenticacion-y-autorizacion.md). Los permisos por rol se describen en [Roles](../producto/roles.md).

El parámetro `id` de `GET /empleados/:id` y de `GET /empleados/:id/qr-image` se convierte a entero con `ParseIntPipe` (`apps/api/src/empleados/empleados.controller.ts:30`). Un valor que no es numérico no llega al servicio.

## Entradas

- **Base de VITA, solo lectura.** Se accede con un pool de `pg` (`apps/api/src/empleados/vita-sync.service.ts:46`). Los parámetros de conexión llegan por `ConfigService`. Las variables están en [Configuración](../referencia/configuracion.md).
- **Tablas de VITA leídas:** `Empleados`, `Cat_Puestos` y `Cat_Areas` (`apps/api/src/empleados/vita-sync.service.ts:190-192`, `252-254`, `279-281`).
- **Peticiones HTTP:** los identificadores y el UUID de QR de las rutas, y `body.ids` en `POST /empleados/enviar-qr` (`apps/api/src/empleados/empleados.controller.ts:63`).
- **Disparo programado:** el decorador `@Cron` con `CronExpression.EVERY_5_MINUTES` (`apps/api/src/empleados/vita-sync.service.ts:79`).

## Salidas

- **Filas de `MeroEmpleado`** escritas por la sincronización (ver [Reglas de sincronización](#reglas-de-sincronización)).
- **JSON de consulta:** listado, detalle y búsqueda por UUID de QR (`apps/api/src/empleados/empleados.controller.ts:24`, `29`, `34`).
- **Imagen PNG del QR:** el controlador responde con `res.send` y `Content-Type` `image/png` (`apps/api/src/empleados/empleados.controller.ts:45`). Con `@Res()`, Nest no serializa el retorno del método.
- **Respuesta de `POST /empleados/sync`:** un objeto que combina el resultado de `syncAll` con el de `ensureQrsForActivos` (`apps/api/src/empleados/empleados.controller.ts:53`).
- **Correo con el QR:** `enviarQr` envía el QR a la lista de ids recibida en `body.ids`. Si el cuerpo no trae `ids`, la lista es vacía y el envío no tiene destinatarios (`apps/api/src/empleados/empleados.controller.ts:63`).

## Reglas de sincronización

Estas reglas describen el contrato de `VitaSyncService`.

- **Estado activo.** Un empleado de VITA es activo cuando `ID_Estatus` vale `1` (`apps/api/src/empleados/vita-sync.service.ts:111`, `203`).
- **Campos que escribe la sincronización.** Solo estos campos de `MeroEmpleado`: `idVita`, `uuidQr`, `nombre`, `apellidos`, `idAreaVita` y `activo` (`apps/api/src/empleados/vita-sync.service.ts:117`, `122-129`).
- **Apellidos.** Se forman uniendo `Apellido_Paterno` y `Apellido_Materno` con un espacio. Los valores nulos se omiten (`apps/api/src/empleados/vita-sync.service.ts:125`).
- **UUID de QR.** Se genera solo al crear el registro. El upsert no lo actualiza (`apps/api/src/empleados/vita-sync.service.ts:123`, `131-138`).
- **Desactivación.** Un registro de MERO con `activo=true` cuyo `idVita` no está activo en VITA pasa a `activo=false` (`apps/api/src/empleados/vita-sync.service.ts:151-164`).
- **No se borran registros.** La sincronización solo cambia `activo`. No elimina filas (`apps/api/src/empleados/vita-sync.service.ts:158-161`).
- **Lista vacía de VITA.** Si la consulta no devuelve filas, `syncAll` termina sin desactivar empleados (`apps/api/src/empleados/vita-sync.service.ts:104-107`).
- **Error individual.** Un error en un empleado se registra y suma al contador de errores. El lote continúa (`apps/api/src/empleados/vita-sync.service.ts:142-147`).
- **Resultado del lote.** `syncAll` devuelve contadores, incluso parciales, y no lanza excepciones (`apps/api/src/empleados/vita-sync.service.ts:80-82`). La copia programada descarta ese resultado (`apps/api/src/empleados/vita-sync.service.ts:173`).
- **Sincronización por ID.** Devuelve `null` si el empleado no existe en VITA (`apps/api/src/empleados/vita-sync.service.ts:197-199`).
- **Consultas directas a VITA.** El listado y el detalle leen VITA sin escribir en MERO (`apps/api/src/empleados/vita-sync.service.ts:244`, `269`).
- **Errores de conexión a VITA.** `queryVitaEmpleados` devuelve `[]` cuando la consulta falla (`apps/api/src/empleados/vita-sync.service.ts:259-261`). Si la conexión inicial falla, se emite una advertencia y el pool queda creado (`apps/api/src/empleados/vita-sync.service.ts:64-68`). Por eso `syncAll` recibe el mismo resultado para una tabla vacía y para un fallo de VITA. Ver [Errores conocidos](../verdad/errores-conocidos.md).

## Dependencias

| Dependencia | Uso | Cita |
|---|---|---|
| `PrismaService` | Lectura y escritura de `MeroEmpleado` | `apps/api/src/empleados/vita-sync.service.ts:11`, `39` |
| `ConfigService` (`@nestjs/config`) | Parámetros de conexión a VITA | `apps/api/src/empleados/vita-sync.service.ts` |
| `pg` (Pool) | Conexión de solo lectura a VITA | `apps/api/src/empleados/vita-sync.service.ts:9`, `46` |
| `@nestjs/schedule` | Disparo cada 5 minutos | `apps/api/src/empleados/vita-sync.service.ts:8`, `79` |
| `uuid` (`uuidv4`) | Generación del `uuidQr` | `apps/api/src/empleados/vita-sync.service.ts:10`, `123` |
| `JwtAuthGuard` | Autenticación de los endpoints | `apps/api/src/auth/guards/jwt-auth.guard.ts` |
| Modelo `MeroEmpleado` | Entidad escrita | [Modelo de datos](modelo-de-datos-prisma.md) |

## Límites

- **Sentido único.** El componente lee de VITA y nunca escribe en ella.
- **Campos acotados.** La sincronización escribe solo los seis campos listados en [Reglas de sincronización](#reglas-de-sincronización).
- **Sin borrado.** Un empleado que deja de estar activo en VITA queda con `activo=false`.
- **Controlador sin escritura directa.** El controlador delega en los servicios. Las escrituras ocurren en `VitaSyncService` y en el envío de QR.
- **Disparo programado sin resultado.** La copia cada 5 minutos no informa sus contadores (`apps/api/src/empleados/vita-sync.service.ts:173`).
- **Fallos de VITA indistinguibles.** Una tabla vacía y un fallo de conexión producen el mismo resultado de lectura.

## Relacionados

- [Entidades](../referencia/entidades.md): entidad `MeroEmpleado`.
- [Tareas](../referencia/tareas.md): disparo cada 5 minutos.
- [Configuración](../referencia/configuracion.md): variables `VITA_DB_*`.
- [Errores conocidos](../verdad/errores-conocidos.md) y [Limitaciones](../verdad/limitaciones.md).
- [Asignación de actividades por escaneo QR](../producto/funcionalidades/asignacion-de-actividades-por-escaneo-qr.md): uso del código QR de empleado.
