# Componente: Capturas y rechazos

**En pocas palabras.** Este componente registra las capturas de producción de cada asignación y los rechazos asociados a esas capturas. También permite consultar los rechazos por captura o por asignación, y las capturas por asignación. Solo los roles de administración y encargado pueden registrar capturas y rechazos, mientras que cualquier usuario autenticado puede consultarlos.

## Responsabilidad

Este componente registra las capturas de producción y los rechazos asociados a ellas. También consulta los rechazos por captura o por asignación, y las capturas por asignación. La regla de negocio del flujo de captura está en [Captura de producción y registro de rechazos](../producto/funcionalidades/captura-de-produccion-y-registro-de-rechazos.md).

## Dónde vive

- `apps/api/src/capturas/capturas.controller.ts`: controlador de la ruta base `/capturas`.
- `apps/api/src/capturas/capturas.module.ts`: módulo de NestJS que registra el controlador y el servicio de capturas.
- `apps/api/src/rechazos/rechazos.controller.ts`: controlador de la ruta base `/rechazos`.
- `apps/api/src/rechazos/rechazos.service.spec.ts`: pruebas del servicio de rechazos.

La lógica de negocio y la persistencia están en `CapturasService` y `RechazosService`. El controlador de rechazos delega en `RechazosService` sin lógica propia (`apps/api/src/rechazos/rechazos.controller.ts:31`).

## Endpoints

Los cinco endpoints del componente son los que lista [Referencia de endpoints](../referencia/endpoints.md).

| Método | Ruta | Acceso | Cita |
|---|---|---|---|
| POST | `/capturas` | ADMIN, ENCARGADO | `apps/api/src/capturas/capturas.controller.ts:24` |
| GET | `/capturas/asignacion/:asignacionId` | Usuario autenticado (JwtAuthGuard). Sin decorador @Roles en el método. | `apps/api/src/capturas/capturas.controller.ts:30` |
| POST | `/rechazos` | ADMIN, ENCARGADO | `apps/api/src/rechazos/rechazos.controller.ts:23` |
| GET | `/rechazos/captura/:capturaId` | Usuario autenticado (JwtAuthGuard). Sin decorador @Roles en el método. | `apps/api/src/rechazos/rechazos.controller.ts:29` |
| GET | `/rechazos/asignacion/:asignacionId` | Usuario autenticado (JwtAuthGuard). Sin decorador @Roles en el método. | `apps/api/src/rechazos/rechazos.controller.ts:34` |

Los guards `JwtAuthGuard` y `RolesGuard` se aplican a nivel de clase en los dos controladores (`apps/api/src/capturas/capturas.controller.ts:19`, `apps/api/src/rechazos/rechazos.controller.ts:18`).

Los roles del sistema son ADMIN, ENCARGADO y CONSULTOR, según [Roles](../producto/roles.md).

## Entradas

- **Cuerpo del alta de captura:** se tipa como `CreateCapturaDto` (`apps/api/src/capturas/capturas.controller.ts:25`). El DTO se define en `apps/api/src/capturas/dto/create-captura.dto.ts`.
- **Cuerpo del alta de rechazo:** se tipa como `CreateRechazoDto` (`apps/api/src/rechazos/rechazos.controller.ts:26`).
- **Identificadores de ruta:** `asignacionId` y `capturaId` llegan por ruta. `ParseIntPipe` los convierte a entero antes de llegar al método (`apps/api/src/capturas/capturas.controller.ts:31`, `apps/api/src/rechazos/rechazos.controller.ts:30`, `apps/api/src/rechazos/rechazos.controller.ts:35`).
- **Usuario autenticado:** el id del autor se toma de `req.user.id`. `JwtAuthGuard` llena ese objeto. El cliente no envía el autor en el cuerpo (`apps/api/src/capturas/capturas.controller.ts:26`, `apps/api/src/rechazos/rechazos.controller.ts:26`).

## Salidas

- El alta de captura devuelve lo que devuelve `CapturasService.create`.
- El alta de rechazo devuelve lo que devuelve `RechazosService.create`.
- Las consultas por asignación o por captura devuelven lo que devuelven `CapturasService.findByAsignacion`, `RechazosService.findByCaptura` y `RechazosService.findByAsignacion`. El controlador no transforma la respuesta.

Las entidades que persiste el componente se describen en [Entidades](../referencia/entidades.md).

## Dependencias

- **Guards y decoradores de autenticación:** `JwtAuthGuard`, `RolesGuard` y el decorador `Roles`. Todas las rutas del componente llevan los guards a nivel de clase (`apps/api/src/capturas/capturas.controller.ts:19`, `apps/api/src/rechazos/rechazos.controller.ts:18`). El mecanismo está en [Autenticación y autorización](./autenticacion-y-autorizacion.md).
- **Módulo de métricas:** `CapturasModule` importa `MetricasModule` (`apps/api/src/capturas/capturas.module.ts:7`), de modo que `CapturasService` puede usar sus providers. El controlador de capturas no lo usa directamente. Las métricas se describen en `apps/api/src/metricas/metricas.module.ts`.
- **Asignaciones:** las capturas y los rechazos se identifican por asignación. El alta y la consulta de asignaciones están en [Asignaciones](./asignaciones.md).
- **Persistencia:** el servicio accede a la base de datos a través de Prisma. Ver [Modelo de datos (Prisma)](./modelo-de-datos-prisma.md).

## Exportación del módulo

`CapturasModule` exporta `CapturasService` (`apps/api/src/capturas/capturas.module.ts:10`). Cualquier módulo que importe `CapturasModule` puede inyectar ese servicio. El módulo de rechazos no aparece en los archivos de este componente; sus providers se describen en el código de `apps/api/src/rechazos/`.

## Límites

- El componente expone solo los cinco endpoints de la tabla. No expone rutas para editar ni borrar capturas o rechazos.
- Las limitaciones generales del sistema están en [Limitaciones](../verdad/limitaciones.md). Las inconsistencias conocidas del código están en [Errores conocidos](../verdad/errores-conocidos.md).
- El comportamiento que requiere ejecutar el sistema está en [Estado real](../verdad/estado-real.md).
