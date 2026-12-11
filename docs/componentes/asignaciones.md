# Componente Asignaciones

**En pocas palabras.** Este componente registra qué actividad realiza cada empleado, quién lo encarga y desde qué hora, y cierra cada registro con su hora de fin y su duración. Distingue dos tipos de asignación, las directas, ligadas a un área, subárea y modelo, y las indirectas, ligadas a una actividad indirecta, y ambas se registran al escanear el código QR del empleado. Forma parte del módulo MERO y sus datos sirven de base a otras partes del sistema, como las métricas.

## Responsabilidad

El componente registra las asignaciones de actividades a empleados. Una asignación une un empleado, un encargado y una actividad desde una hora de inicio. Se cierra con hora de fin y duración en minutos. Existen dos tipos:

- **DIRECTA**: actividad de área, subárea y modelo. Se registra por escaneo de QR.
- **INDIRECTA**: actividad indirecta. También se registra por escaneo de QR.

El flujo de uso está en [asignacion-de-actividades-por-escaneo-qr.md](../producto/funcionalidades/asignacion-de-actividades-por-escaneo-qr.md). Las rutas del componente están en [endpoints.md](../referencia/endpoints.md).

El componente pertenece al módulo MERO de la API. Las horas y fechas se calculan en la zona America/Mexico_City (`apps/api/src/asignaciones/asignaciones.service.ts:nowMxParts`).

## Ubicación

| Archivo | Rol |
|---|---|
| `apps/api/src/asignaciones/asignaciones.controller.ts` | Recibe las peticiones HTTP de la ruta base `/asignaciones` y delega en el servicio. |
| `apps/api/src/asignaciones/asignaciones.service.ts` | Contiene las reglas de asignación, cierre, consulta y cálculo de duración. |
| `apps/api/src/asignaciones/asignaciones.module.ts` | Declara el controlador y el servicio. Importa `EmpleadosModule` y exporta `AsignacionesService`. |
| `apps/api/src/asignaciones/dto/scan-qr.dto.ts` | Define el cuerpo de escaneo directo (`ScanQrDto`). |

## Entradas

Todas las rutas del controlador exigen JWT. El guard se aplica a nivel de clase (`apps/api/src/asignaciones/asignaciones.controller.ts:18`). El mecanismo de inicio de sesión y de roles está en [autenticacion-y-autorizacion.md](autenticacion-y-autorizacion.md).

**Escaneo directo.** El cuerpo es `ScanQrDto` (`apps/api/src/asignaciones/dto/scan-qr.dto.ts:4-13`):

- `uuidQr`: UUID válido del código QR del empleado, validado con `IsUUID` (`apps/api/src/asignaciones/dto/scan-qr.dto.ts:4`).
- `areaId`, `subtareaId`, `modeloId`: enteros, validados con `IsInt` (`apps/api/src/asignaciones/dto/scan-qr.dto.ts:7`, `:10`, `:13`).

Los cuatro campos son obligatorios para la validación de class-validator (`apps/api/src/asignaciones/dto/scan-qr.dto.ts:4-13`).

**Escaneo indirecto.** El cuerpo es `ScanIndirectaDto`, definido en `apps/api/src/asignaciones/asignaciones.service.ts:ScanIndirectaDto`. La actividad indirecta se identifica por su id (`apps/api/src/asignaciones/asignaciones.service.ts:197`).

**Usuario que registra.** En ambos escaneos el usuario se toma de `req.user.id`, es decir, del token, no del cuerpo (`apps/api/src/asignaciones/asignaciones.controller.ts:25` y `:31`).

**Parámetros de consulta.**

- `areaId` en listados de activas y del día es opcional. Si no resulta un número finito, se ignora y el listado incluye todas las áreas (`apps/api/src/asignaciones/asignaciones.controller.ts:40` y `:49`).
- Identificador de empleado: entero. `ParseIntPipe` responde error de validación para otros valores antes de llegar al servicio (`apps/api/src/asignaciones/asignaciones.controller.ts:58`).
- `fecha` en consulta por empleado es opcional. Se envía al servicio como cadena (`apps/api/src/asignaciones/asignaciones.controller.ts:61`).
- Identificador de asignación en detalle y finalización: entero, con `ParseIntPipe` (`apps/api/src/asignaciones/asignaciones.controller.ts:77`).

## Salidas

Las salidas son asignaciones o errores HTTP.

**Escaneo directo** (`apps/api/src/asignaciones/asignaciones.service.ts:84-113`):

- Si el QR no corresponde a un empleado, responde NotFound. Si el empleado está inactivo, responde BadRequest (`apps/api/src/asignaciones/asignaciones.service.ts:84`).
- Si el empleado tiene una asignación activa con el mismo encargado, área, subárea y modelo, devuelve esa asignación sin crear otra. No cambia sus campos (`apps/api/src/asignaciones/asignaciones.service.ts:102`-`:103`).
- Si la asignación activa es distinta, la cierra con `horaFin`, `activa = false` y `duracionMinutos`. Después crea una asignación DIRECTA con `activa = true` (`apps/api/src/asignaciones/asignaciones.service.ts:110`-`:113`).

**Escaneo indirecto** (`apps/api/src/asignaciones/asignaciones.service.ts:197-228`):

- Si la actividad indirecta no existe o no está activa, responde NotFound (`apps/api/src/asignaciones/asignaciones.service.ts:197`).
- Cierra cualquier asignación activa del empleado, sin distinguir tipo (`apps/api/src/asignaciones/asignaciones.service.ts:208`).
- Crea una asignación INDIRECTA con `subtareaId` y `modeloId` nulos (`apps/api/src/asignaciones/asignaciones.service.ts:218`-`:224`).

**Finalización** (`apps/api/src/asignaciones/asignaciones.service.ts:137`):

- Si la asignación ya está inactiva, responde BadRequest.
- Si está activa, la cierra con la hora actual y la duración calculada.

**Consultas** (`apps/api/src/asignaciones/asignaciones.service.ts:152-172`):

- **Activas**: filtra por `activa = true` y por la fecha de hoy en CDMX (`America/Mexico_City`). Puede filtrar por área. No filtra por tipo, así que incluye INDIRECTA (`apps/api/src/asignaciones/asignaciones.service.ts:157`).
- **Del día**: filtra por la fecha de hoy y por tipo DIRECTA (`apps/api/src/asignaciones/asignaciones.service.ts:152`).
- **Por empleado**: filtra por fecha solo si se envía. Ordena por fecha descendente y luego por creación descendente (`apps/api/src/asignaciones/asignaciones.service.ts:172`).
- **Detalle**: devuelve una asignación por id.

**Cálculo de fechas y duración.** La fecha se guarda como medianoche UTC del día calculado en CDMX, en un campo `@db.Date` (`apps/api/src/asignaciones/asignaciones.service.ts:60`). La duración se calcula con `calcularDuracion`, que devuelve 0 cuando la hora de fin es igual o anterior a la de inicio (`apps/api/src/asignaciones/asignaciones.service.ts:30`).

## Reglas de escritura

Campos que escribe el servicio, con su línea de origen:

- `activa`: `apps/api/src/asignaciones/asignaciones.service.ts:113`, `:128`, `:144`, `:212`, `:228`.
- `horaFin` y `duracionMinutos`: `apps/api/src/asignaciones/asignaciones.service.ts:113`, `:127`, `:144`, `:212`, `:227`.
- `empleadoId`, `encargadoId`, `areaId`, `subtareaId`, `modeloId`, `tipo`, `actividadIndirectaId`: `apps/api/src/asignaciones/asignaciones.service.ts:119-124` y `:218-224`.
- `fecha` y `horaInicio`: `apps/api/src/asignaciones/asignaciones.service.ts:125-126` y `:225-226`.

Otro componente también escribe en este modelo. La limpieza programada modifica `activa` y `horaFin` (`apps/api/src/limpieza/limpieza.service.ts:36-37`). Ver [limpieza-programada.md](limpieza-programada.md).

**Fecha.** Se guarda como medianoche UTC del día calculado en CDMX, en un campo de tipo fecha (`apps/api/src/asignaciones/asignaciones.service.ts:60`).

**Duración.** `calcularDuracion` devuelve 0 cuando la hora de fin es igual o anterior a la de inicio (`apps/api/src/asignaciones/asignaciones.service.ts:30`). No calcula cruces de medianoche.

**Re-escaneo.** Un re-escaneo que coincide con la asignación activa no cambia ningún campo. Conserva `horaInicio` (`apps/api/src/asignaciones/asignaciones.service.ts:102-103`).

## Dependencias

| Dependencia | Uso | Referencia |
|---|---|---|
| `EmpleadosService.findByQr` | Resuelve el empleado a partir del UUID del QR (`apps/api/src/empleados/empleados.service.ts`). | [empleados-y-sincronizacion-con-vita.md](empleados-y-sincronizacion-con-vita.md) |
| `PrismaService` | Lee y escribe los modelos `meroAsignacion` y `meroActividadIndirecta` (`apps/api/src/prisma/prisma.service.ts`). | [modelo-de-datos-prisma.md](modelo-de-datos-prisma.md) |
| `JwtAuthGuard` | Exige token en todas las rutas (`apps/api/src/auth/guards/jwt-auth.guard`). | [autenticacion-y-autorizacion.md](autenticacion-y-autorizacion.md) |
| `class-validator` | Valida `ScanQrDto` con `IsUUID` e `IsInt` (`apps/api/src/asignaciones/dto/scan-qr.dto.ts:1`). | - |
| `EmpleadosModule` | Importado por el módulo para acceder a sus providers exportados (`apps/api/src/asignaciones/asignaciones.module.ts:7`). | [api-principal-nestjs.md](api-principal-nestjs.md) |

`AsignacionesService` se exporta desde `apps/api/src/asignaciones/asignaciones.module.ts:10`. Otros módulos que importen `AsignacionesModule` pueden inyectarlo.

Entidades del componente: [entidades.md](../referencia/entidades.md).

## Límites

- **Alcance.** El componente registra asignaciones y su cierre. No registra producción ni rechazos. Eso corresponde a [capturas-y-rechazos.md](capturas-y-rechazos.md).
- **Duración.** `calcularDuracion` no calcula cruces de medianoche. En ese caso devuelve 0 (`apps/api/src/asignaciones/asignaciones.service.ts:30`).
- **Pruebas.** El componente no tiene archivos de prueba propios. Los dos archivos de prueba del repositorio cubren métricas y rechazos (`apps/api/src/metricas/metricas.service.spec.ts`, `apps/api/src/rechazos/rechazos.service.spec.ts`).
- **Inconsistencias conocidas.** Se registran en [errores-conocidos.md](../verdad/errores-conocidos.md). Las limitaciones generales están en [limitaciones.md](../verdad/limitaciones.md).
