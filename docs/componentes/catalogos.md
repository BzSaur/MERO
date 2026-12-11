# Catálogos

**En pocas palabras.** El componente Catálogos es la parte de la API que permite consultar y mantener los catálogos de referencia del sistema: áreas, subtareas, modelos, estándares y actividades indirectas. Solo los administradores pueden crear, modificar o dar de baja estos registros, y el resto de los usuarios autenticados solo puede consultarlos según su rol. Cada catálogo se atiende por separado, y las reglas de acceso se aplican antes de que la petición llegue a la lógica de negocio.

## Responsabilidad

El componente Catálogos expone la API REST de cinco catálogos: áreas, subtareas, modelos, estándares y actividades indirectas. Cada catálogo tiene un controlador propio en `apps/api/src/catalogos/`. Cada controlador delega cada operación en su servicio. Los controladores no contienen reglas de negocio.

Las reglas de uso de cada catálogo están en [producto/funcionalidades/mantenimiento-de-catalogos.md](../producto/funcionalidades/mantenimiento-de-catalogos.md).

## Dónde vive

- Carpeta: `apps/api/src/catalogos/`.
- Controladores, todos en esa carpeta: `apps/api/src/catalogos/areas.controller.ts`, `apps/api/src/catalogos/subtareas.controller.ts`, `apps/api/src/catalogos/modelos.controller.ts`, `apps/api/src/catalogos/estandares.controller.ts` y `apps/api/src/catalogos/actividades-indirectas.controller.ts`.
- Rutas base: `catalogos/areas` (`apps/api/src/catalogos/areas.controller.ts:19`), `catalogos/actividades-indirectas` (`apps/api/src/catalogos/actividades-indirectas.controller.ts:23`) y `/catalogos/estandares` (`apps/api/src/catalogos/estandares.controller.ts:20`).
- La API principal que aloja estos controladores se describe en [componentes/api-principal-nestjs.md](api-principal-nestjs.md).
- Los guards `JwtAuthGuard` y `RolesGuard` y el decorador `Roles` están en `apps/api/src/auth/`. Su mecanismo se describe en [componentes/autenticacion-y-autorizacion.md](autenticacion-y-autorizacion.md).

El componente expone 28 endpoints en sus cinco controladores: 5 en áreas, 5 en subtareas, 5 en modelos, 7 en estándares y 6 en actividades indirectas. El sistema completo expone 54 endpoints. La lista completa de ambos está en [referencia/endpoints.md](../referencia/endpoints.md).

## Rutas base

| Catálogo | Ruta base | Controlador |
|---|---|---|
| Áreas | `catalogos/areas` | `apps/api/src/catalogos/areas.controller.ts:19` |
| Subtareas | `catalogos/subtareas` | `apps/api/src/catalogos/subtareas.controller.ts:20` |
| Modelos | `catalogos/modelos` | `apps/api/src/catalogos/modelos.controller.ts:20` |
| Estándares | `catalogos/estandares` | `apps/api/src/catalogos/estandares.controller.ts:20` |
| Actividades indirectas | `catalogos/actividades-indirectas` | `apps/api/src/catalogos/actividades-indirectas.controller.ts:23` |

## Entradas

Los controladores de catálogos reciben datos por la ruta, por la query string, por el cuerpo de la petición y, en un caso, por el usuario autenticado.

| Entrada | Dónde se recibe | Detalle |
|---|---|---|
| Identificador en la ruta (`:id`) | Controladores de los cinco catálogos | Se convierte a entero con `ParseIntPipe`. Un valor que no sea entero responde error y no llega al servicio. Ejemplo: `apps/api/src/catalogos/areas.controller.ts:36` |
| Query `subtareaId` y `modeloId` | Búsqueda de estándar vigente | Ambos se convierten a entero con `ParseIntPipe`. Si falta uno o no es entero, la petición se rechaza antes de llegar al servicio. `apps/api/src/catalogos/estandares.controller.ts:44` |
| Cuerpo de alta | `POST` de cada catálogo | `CreateAreaDto`, `CreateSubtareaDto`, `CreateModeloDto`, `CreateEstandarDto` y `CreateActividadIndirectaDto`. Cada controlador recibe el cuerpo con `@Body` y lo pasa al servicio. `apps/api/src/catalogos/areas.controller.ts:26` |
| Cuerpo de modificación | `PATCH` de cada catálogo | `UpdateAreaDto`, `UpdateSubtareaDto`, `UpdateModeloDto`, `UpdateEstandarDto` y `UpdateActividadIndirectaDto`. `apps/api/src/catalogos/modelos.controller.ts:42` |
| Cuerpo de carga masiva | `POST /catalogos/estandares/bulk` | `BulkUpsertEstandarDto`. `apps/api/src/catalogos/estandares.controller.ts:32` |
| Usuario autenticado | Alta de actividades indirectas | El controlador toma `req.user.id` y lo pasa al servicio junto con el DTO. `apps/api/src/catalogos/actividades-indirectas.controller.ts:31` |

Los controladores no declaran un pipe de validación para el cuerpo. El servicio recibe el cuerpo tal como llega al controlador, y su forma la definen los DTO del catálogo. `apps/api/src/catalogos/areas.controller.ts:26`, `apps/api/src/catalogos/estandares.controller.ts:59`

## Salidas

- Cada método devuelve la llamada al servicio correspondiente. `apps/api/src/catalogos/subtareas.controller.ts:27`
- La respuesta HTTP es el valor que devuelve cada servicio.
- Las escrituras (alta, modificación y baja) actualizan las entidades de catálogo. Ver [referencia/entidades.md](../referencia/entidades.md).
- Un identificador no entero, o una query faltante o no entera, produce un error de validación. La petición no llega al servicio.
- Una petición sin autenticación o sin el rol requerido se rechaza en los guards. La petición no llega al servicio.

## Control de acceso

El mecanismo tiene tres partes:

1. `JwtAuthGuard` y `RolesGuard` se aplican a nivel de clase en los cinco controladores. Toda ruta del componente pasa por ambos guards.
2. El decorador `@Roles` declara el rol requerido en cada método. El literal `ADMIN` aparece en cada decorador. Ejemplo: `apps/api/src/catalogos/estandares.controller.ts:26`
3. Los métodos de lectura no declaran `@Roles`. Quien puede leer lo decide `RolesGuard`. `apps/api/src/auth/guards/roles.guard.ts`

Los roles del sistema son ADMIN, ENCARGADO y CONSULTOR. Ver [producto/roles.md](../producto/roles.md).

| Catálogo | Lecturas (sin `@Roles`) | Escrituras (solo ADMIN) | Citas |
|---|---|---|---|
| Áreas | Listado y consulta por id | Alta, modificación y baja | `areas.controller.ts:25, 31, 36, 41, 47` |
| Subtareas | Listado y consulta por id | Alta, modificación y baja | `subtareas.controller.ts:25, 30, 36, 41, 47` |
| Modelos | Listado y consulta por id | Alta, modificación y baja | `modelos.controller.ts:25, 30, 35, 41, 47` |
| Estándares | Listado, vigente y consulta por id | Alta, carga masiva, modificación y baja | `estandares.controller.ts:26, 32, 37, 44, 51, 56, 65` |
| Actividades indirectas | Listado de activas | Listado de todas (incluye inactivas), alta, modificación y baja | `actividades-indirectas.controller.ts:35, 41, 52, 61` |

## Dependencias

| Dependencia | Función | Dónde |
|---|---|---|
| `AreasService` | Lógica del catálogo de áreas | `apps/api/src/catalogos/areas.service.ts` |
| `SubtareasService` | Lógica del catálogo de subtareas | `apps/api/src/catalogos/subtareas.service.ts` |
| `ModelosService` | Lógica del catálogo de modelos | `apps/api/src/catalogos/modelos.service.ts` |
| `EstandaresService` | Lógica de estándares, incluida la carga masiva y la búsqueda de vigente | `apps/api/src/catalogos/estandares.service.ts` |
| `ActividadesIndirectasService` | Lógica de actividades indirectas | `apps/api/src/catalogos/actividades-indirectas.service.ts` |
| `JwtAuthGuard` | Verifica la autenticación JWT | `apps/api/src/auth/guards/jwt-auth.guard.ts` |
| `RolesGuard` | Verifica el rol requerido | `apps/api/src/auth/guards/roles.guard.ts` |
| Decorador `Roles` | Declara el rol requerido por método | `apps/api/src/auth/decorators/roles.decorator.ts` |
| `ParseIntPipe` | Convierte parámetros y query a entero | `@nestjs/common` |

La persistencia va por los servicios. El modelo de datos está en [componentes/modelo-de-datos-prisma.md](modelo-de-datos-prisma.md).

## Límites

- El componente no decide si una baja es física o lógica. Cada controlador delega la baja en su servicio. `apps/api/src/catalogos/subtareas.controller.ts:48` y `apps/api/src/catalogos/actividades-indirectas.controller.ts:63`
- El componente no gestiona usuarios, sesiones ni tokens. Esa parte está en [componentes/autenticacion-y-autorizacion.md](autenticacion-y-autorizacion.md).
- El componente no gestiona asignaciones ni capturas. Esas partes están en [componentes/asignaciones.md](asignaciones.md) y [componentes/capturas-y-rechazos.md](capturas-y-rechazos.md).
- Los identificadores son enteros. El componente no usa otro tipo de identificador.
- Las limitaciones conocidas del sistema están en [verdad/limitaciones.md](../verdad/limitaciones.md). Las inconsistencias del código están en [verdad/errores-conocidos.md](../verdad/errores-conocidos.md). El comportamiento en ejecución está en [verdad/estado-real.md](../verdad/estado-real.md).
