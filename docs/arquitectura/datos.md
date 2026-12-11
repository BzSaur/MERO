# Datos: entidades principales y relaciones

**En pocas palabras.** Este documento describe las entidades de datos del sistema y cómo se relacionan entre sí: catálogos de áreas, subtareas, modelos y estándares, empleados y usuarios, asignaciones, capturas, rechazos y resúmenes bimestrales. Sirve para entender cómo se encadena un registro de producción desde el empleado hasta el resumen por periodo. Forma la base de datos sobre la que trabaja la API.

Este documento describe las entidades que el esquema Prisma declara y cómo se relacionan entre sí. El esquema completo, con todos los campos, está en [referencia/entidades.md](../referencia/entidades.md). El modelo tal como lo usa la API está en [componentes/modelo-de-datos-prisma.md](../componentes/modelo-de-datos-prisma.md).

El esquema declara 12 modelos y 2 enumeraciones (`apps/api/prisma/schema.prisma:Rol`, `apps/api/prisma/schema.prisma:TipoAsignacion`). Cada modelo se mapea a una tabla con prefijo `mero_` mediante `@@map`.

## Diagrama de entidades

Relaciones que declara el código. Cada línea une la entidad referenciada (1) con la que guarda la referencia (N).

```mermaid
erDiagram
  MeroArea ||--o{ MeroSubtarea : "subtareas"
  MeroArea ||--o{ MeroAsignacion : "asignaciones"
  MeroArea ||--o{ MeroUsuario : "usuarios"
  MeroArea ||--o{ MeroResumenBimestral : "resumenes"
  MeroSubtarea ||--o{ MeroEstandar : "estandares"
  MeroSubtarea ||--o{ MeroAsignacion : "asignaciones"
  MeroSubtarea ||--o{ MeroResumenBimestral : "resumenes"
  MeroModelo ||--o{ MeroEstandar : "estandares"
  MeroModelo ||--o{ MeroAsignacion : "asignaciones"
  MeroModelo ||--o{ MeroResumenBimestral : "resumenes"
  MeroActividadIndirecta ||--o{ MeroAsignacion : "asignaciones"
  MeroEmpleado ||--o{ MeroAsignacion : "asignaciones"
  MeroEmpleado ||--o{ MeroResumenBimestral : "resumenes"
  MeroAsignacion ||--o{ MeroCaptura : "capturas"
  MeroCaptura ||--o{ MeroRechazo : "rechazos"
```

## Grupos de entidades

| Grupo | Entidades | Función en el modelo |
|---|---|---|
| Catálogos | MeroArea, MeroSubtarea, MeroModelo, MeroEstandar, MeroActividadIndirecta | Definen el trabajo: áreas, subtareas, modelos (SKU), estándares de productividad y actividades indirectas. |
| Personas y acceso | MeroEmpleado, MeroUsuario | Empleados operativos (con código QR) y usuarios que inician sesión en el sistema. |
| Operación | MeroAsignacion, MeroCaptura, MeroRechazo | Registran qué hace cada empleado, cuánto produce y cuánto se rechaza. |
| Histórico | MeroResumenBimestral | Guarda totales por periodo bimestral y por empleado, área, subtarea y modelo. |
| Trazabilidad | MeroAuditoria | Registra acciones sobre otras tablas. |

Las entidades de catálogo son la base de las asignaciones. Las asignaciones son el centro de la operación. Las capturas y los rechazos cuelgan de ellas. El resumen bimestral se alimenta de las tres capas anteriores.

## Catálogos

### MeroArea

Agrupa subtareas, usuarios, asignaciones y resúmenes. Tiene nombre, descripción, indicador `activo` y auditoría de fechas (`apps/api/prisma/schema.prisma:MeroArea`, línea 26).

Relaciones:

- Tiene muchas `MeroSubtarea` (`subtareas`).
- Tiene muchos `MeroUsuario` (`usuarios`), que la referencian de forma opcional.
- Tiene muchas `MeroAsignacion` (`asignaciones`) y muchos `MeroResumenBimestral` (`resumenes`).

### MeroSubtarea

Pertenece a una `MeroArea` (campo `areaId`, obligatorio). Tiene estándares, asignaciones y resúmenes (`apps/api/prisma/schema.prisma:MeroSubtarea`, línea 43).

### MeroModelo

Representa un modelo o SKU (`nombreSku`). Tiene estándares, asignaciones y resúmenes (`apps/api/prisma/schema.prisma:MeroModelo`, línea 61).

### MeroEstandar

Asocia una subtarea con un modelo y guarda `piezasPorHora` con una fecha `vigenteDesde`. Por eso una combinación subtarea-modelo puede tener varios estándares en el tiempo. El índice `idx_estandar_vigente` ordena `vigenteDesde` de forma descendente para leer el vigente (`apps/api/prisma/schema.prisma:MeroEstandar`, línea 77).

Relaciones: obligatoria con `MeroSubtarea` (`subtareaId`) y obligatoria con `MeroModelo` (`modeloId`).

### MeroActividadIndirecta

Catálogo de actividades que no producen piezas (`apps/api/prisma/schema.prisma:MeroActividadIndirecta`, línea 96). Lo referencian las asignaciones de tipo `INDIRECTA`.

## Personas y acceso

### MeroEmpleado

Persona operativa identificada por `idVita` y `uuidQr`, ambos únicos (`apps/api/prisma/schema.prisma:MeroEmpleado`, línea 112). Guarda `idAreaVita`, que es el área del sistema VITA y no una clave a `MeroArea`. Tiene asignaciones y resúmenes.

La sincronización de empleados con VITA se describe en [componentes/empleados-y-sincronizacion-con-vita.md](../componentes/empleados-y-sincronizacion-con-vita.md).

### MeroUsuario

Cuenta que inicia sesión. Guarda `email` único, `passwordHash` y el rol (`apps/api/prisma/schema.prisma:MeroUsuario`, línea 131). El valor `rol` usa la enumeración `Rol` con los valores ADMIN, ENCARGADO y CONSULTOR (`apps/api/prisma/schema.prisma:Rol`).

Puede tener `areaId` opcional. Es el encargado de asignaciones, y también registra capturas y rechazos. Los roles y sus permisos están en [producto/roles.md](../producto/roles.md).

El campo `rol` se escribe desde varios archivos. Ver [verdad/errores-conocidos.md](../verdad/errores-conocidos.md) (INC-001).

## Operación

### MeroAsignacion

Registra un periodo en que un empleado trabaja en una actividad, en una fecha y con hora de inicio y de fin (`apps/api/prisma/schema.prisma:MeroAsignacion`, línea 151).

- `tipo` usa `TipoAsignacion` (`DIRECTA` o `INDIRECTA`). El valor por defecto es `DIRECTA`.
- Una asignación `DIRECTA` usa `areaId`, `subtareaId` y `modeloId`.
- Una asignación `INDIRECTA` usa `actividadIndirectaId`. Por eso `areaId`, `subtareaId` y `modeloId` son opcionales en el esquema.
- `encargadoId` apunta al `MeroUsuario` que la creó.
- `duracionMinutos` se escribe al cerrar la asignación, según el comentario del campo en `apps/api/prisma/schema.prisma:MeroAsignacion`.
- `activa` marca si la asignación sigue abierta.

Los índices `idx_asignacion_empleado_fecha`, `idx_asignacion_fecha` e `idx_asignacion_encargado_fecha` consultan por empleado, fecha y encargado.

### MeroCaptura

Registra una cantidad de piezas producidas en un `slotHora` de una asignación. Guarda `capturadoPor`, el usuario que capturó (`apps/api/prisma/schema.prisma:MeroCaptura`, línea 183).

Índices: `idx_captura_asignacion_slot` y `idx_captura_created_at` (orden descendente).

### MeroRechazo

Registra piezas rechazadas dentro de una captura: `cantidad`, `motivo` opcional y `registradoPor` (`apps/api/prisma/schema.prisma:MeroRechazo`, línea 203). Un rechazo siempre pertenece a una captura.

## Histórico

### MeroResumenBimestral

Guarda totales por periodo (`periodoInicio`, `periodoFin`) para una combinación de empleado, área, subtarea y modelo (`apps/api/prisma/schema.prisma:MeroResumenBimestral`, línea 219). Incluye:

- `totalPiezas` y `totalRechazos`.
- `minutosIndirectos`, que según el comentario del campo es la suma de `duracionMinutos` de las asignaciones `INDIRECTA` del periodo.
- `horasActivas` y `empleadosCount`.

El resumen no declara clave externa hacia `MeroAsignacion`. Guarda valores agregados, y no las filas que los originan. Sus claves externas apuntan a `MeroEmpleado`, `MeroArea`, `MeroSubtarea` y `MeroModelo`.

Índices: `idx_resumen_periodo_area` e `idx_resumen_periodo_empleado`, ambos por periodo.

## Trazabilidad

### MeroAuditoria

Registra una acción (`accion`), la tabla afectada (`tabla`), el identificador del registro (`registroId`), los datos antes y después en JSON, la IP y la marca de tiempo (`apps/api/prisma/schema.prisma:MeroAuditoria`, línea 247).

`usuarioId` es un entero sin relación declarada en el esquema. La tabla no tiene claves externas. El índice `idx_auditoria_timestamp` ordena por marca de tiempo descendente. La consulta de registros se describe en [componentes/auditoria.md](../componentes/auditoria.md).

## Relaciones y reglas de borrado

La tabla resume cada relación declarada. La regla de borrado viene de la cláusula `ON DELETE` de cada clave externa en las migraciones. Las claves externas se declaran en `apps/api/prisma/migrations/20260219170809_init/migration.sql` y en `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql`.

| Padre | Hijo | Columna en el hijo | Cardinalidad | Borrado del padre | Evidencia |
|---|---|---|---|---|---|
| MeroArea | MeroSubtarea | `area_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260219170809_init/migration.sql:mero_subtareas_area_id_fkey` |
| MeroArea | MeroUsuario | `area_id` | 1:N opcional | SET NULL | `apps/api/prisma/migrations/20260219170809_init/migration.sql:mero_usuarios_area_id_fkey` |
| MeroArea | MeroAsignacion | `area_id` | 1:N opcional | RESTRICT | `apps/api/prisma/migrations/20260219170809_init/migration.sql:mero_asignaciones_area_id_fkey` |
| MeroArea | MeroResumenBimestral | `area_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql:mero_resumenes_bimestrales_area_id_fkey` |
| MeroSubtarea | MeroEstandar | `subtarea_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260219170809_init/migration.sql:mero_estandares_subtarea_id_fkey` |
| MeroSubtarea | MeroAsignacion | `subtarea_id` | 1:N opcional | RESTRICT | `apps/api/prisma/migrations/20260219170809_init/migration.sql:mero_asignaciones_subtarea_id_fkey` |
| MeroSubtarea | MeroResumenBimestral | `subtarea_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql:mero_resumenes_bimestrales_subtarea_id_fkey` |
| MeroModelo | MeroEstandar | `modelo_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260219170809_init/migration.sql:mero_estandares_modelo_id_fkey` |
| MeroModelo | MeroAsignacion | `modelo_id` | 1:N opcional | RESTRICT | `apps/api/prisma/migrations/20260219170809_init/migration.sql:mero_asignaciones_modelo_id_fkey` |
| MeroModelo | MeroResumenBimestral | `modelo_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql:mero_resumenes_bimestrales_modelo_id_fkey` |
| MeroActividadIndirecta | MeroAsignacion | `actividad_indirecta_id` | 1:N opcional | SET NULL | `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql:mero_asignaciones_actividad_indirecta_id_fkey` |
| MeroEmpleado | MeroAsignacion | `empleado_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260219170809_init/migration.sql:mero_asignaciones_empleado_id_fkey` |
| MeroEmpleado | MeroResumenBimestral | `empleado_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql:mero_resumenes_bimestrales_empleado_id_fkey` |
| MeroUsuario | MeroAsignacion (encargado) | `encargado_id` | 1:N opcional | SET NULL | `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql:mero_asignaciones_encargado_id_fkey` |
| MeroUsuario | MeroCaptura | `capturado_por` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql:mero_capturas_capturado_por_fkey` |
| MeroUsuario | MeroRechazo | `registrado_por` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql:mero_rechazos_registrado_por_fkey` |
| MeroAsignacion | MeroCaptura | `asignacion_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260219170809_init/migration.sql:mero_capturas_asignacion_id_fkey` |
| MeroCaptura | MeroRechazo | `captura_id` | 1:N obligatoria | RESTRICT | `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql:mero_rechazos_captura_id_fkey` |

Las relaciones que no aparecen en la tabla no tienen clave externa:

- `MeroAuditoria` no tiene relaciones con otras tablas.
- `MeroResumenBimestral` no tiene relación con `MeroAsignacion`.
- `MeroEstandar` no tiene relación con `MeroAsignacion`. El estándar se consulta por subtarea y modelo.

## Cómo se recorre el modelo

Un registro de producción sigue esta cadena:

1. Un `MeroEmpleado` tiene una `MeroAsignacion`. La asignación indica área, subtarea y modelo si es `DIRECTA`, o una `MeroActividadIndirecta` si es `INDIRECTA`.
2. La asignación recibe una o más `MeroCaptura`, cada una con su `slotHora` y su cantidad.
3. Cada captura puede tener `MeroRechazo`.
4. Al cerrarse el periodo, los datos se agregan en `MeroResumenBimestral`, por empleado, área, subtarea y modelo.

La lógica de captura y rechazos está en [componentes/capturas-y-rechazos.md](../componentes/capturas-y-rechazos.md). La de asignaciones está en [componentes/asignaciones.md](../componentes/asignaciones.md). La limpieza periódica, que genera los resúmenes, está en [componentes/limpieza-programada.md](../componentes/limpieza-programada.md).

## Enumeraciones

| Enumeración | Valores | Evidencia |
|---|---|---|
| `Rol` | ADMIN, ENCARGADO, CONSULTOR | `apps/api/prisma/schema.prisma:Rol` |
| `TipoAsignacion` | DIRECTA, INDIRECTA | `apps/api/prisma/schema.prisma:TipoAsignacion` |

## Claves únicas

| Entidad | Campo | Evidencia |
|---|---|---|
| MeroEmpleado | `idVita` | `apps/api/prisma/schema.prisma:MeroEmpleado` |
| MeroEmpleado | `uuidQr` | `apps/api/prisma/schema.prisma:MeroEmpleado` |
| MeroUsuario | `email` | `apps/api/prisma/schema.prisma:MeroUsuario` |
