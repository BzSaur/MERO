# Modelo de datos (Prisma)

**En pocas palabras.** Este componente define cómo se guardan los datos del sistema en una base PostgreSQL: las tablas, sus relaciones, sus restricciones y las reglas de borrado, descritas con un esquema Prisma y las migraciones que lo aplican. Las entidades cubren catálogos, empleados, usuarios, asignaciones, capturas, rechazos, resúmenes bimestrales y auditoría. No contiene lógica de negocio: las operaciones sobre estos datos viven en la API, que accede a ellos a través de este modelo.

## Responsabilidad

Este componente define las entidades y el esquema de la base de datos PostgreSQL. Lo hace con el esquema Prisma (`apps/api/prisma/schema.prisma`) y con las migraciones SQL que crean y alteran las tablas. El esquema declara 12 entidades y 2 enums (`Rol` y `TipoAsignacion`, en `apps/api/prisma/schema.prisma:Rol` y `apps/api/prisma/schema.prisma:TipoAsignacion`). Cada entidad se mapea a una tabla con prefijo `mero_` mediante `@@map`. El detalle de entidades está en [referencia/entidades.md](../referencia/entidades.md).

Este componente no contiene lógica de negocio. Las operaciones sobre las entidades viven en los componentes de la API, descritos en [componentes/api-principal-nestjs.md](api-principal-nestjs.md).

## Dónde vive

- Esquema: `apps/api/prisma/schema.prisma`.
- Migraciones: `apps/api/prisma/migrations/`, con 3 migraciones de base de datos. Dos de ellas son `apps/api/prisma/migrations/20260219170809_init/migration.sql` (creación inicial) y `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql` (enum `TipoAsignacion`, tablas de actividades indirectas, rechazos y resúmenes bimestrales, y nuevas columnas en asignaciones y capturas).

## Entradas

- La variable `DATABASE_URL`, que el datasource `postgresql` lee en `apps/api/prisma/schema.prisma:datasource`. Su definición está en [referencia/configuracion.md](../referencia/configuracion.md).
- Las definiciones de modelos, campos, enums, índices y relaciones del esquema Prisma.
- Los archivos SQL de la carpeta de migraciones, que son la forma aplicada de la base.

## Salidas

- Tablas PostgreSQL con sus columnas, claves primarias, claves foráneas, índices y restricciones únicas.
- Un cliente Prisma generado con `provider = "prisma-client-js"` y `binaryTargets` `native` y `linux-musl-openssl-3.0.x` (`apps/api/prisma/schema.prisma:generator`).

## Entidades por dominio

| Dominio | Entidades (`apps/api/prisma/schema.prisma`) |
|---|---|
| Catálogos | `MeroArea`, `MeroSubtarea`, `MeroModelo`, `MeroEstandar`, `MeroActividadIndirecta` |
| Empleados | `MeroEmpleado` |
| Usuarios | `MeroUsuario` |
| Operación | `MeroAsignacion`, `MeroCaptura`, `MeroRechazo` |
| Históricos | `MeroResumenBimestral` |
| Auditoría | `MeroAuditoria` |

Los contratos de cada dominio están en [componentes/catalogos.md](catalogos.md), [componentes/empleados-y-sincronizacion-con-vita.md](empleados-y-sincronizacion-con-vita.md), [componentes/asignaciones.md](asignaciones.md), [componentes/capturas-y-rechazos.md](capturas-y-rechazos.md) y [componentes/auditoria.md](auditoria.md).

## Relaciones que fija el esquema

- `MeroSubtarea` pertenece a un `MeroArea`. `MeroEstandar` liga una subtarea con un modelo.
- `MeroUsuario` puede pertenecer a un `MeroArea` (campo opcional `area`).
- `MeroAsignacion` exige un `MeroEmpleado`. Los campos `encargado`, `area`, `subtarea`, `modelo` y `actividadIndirecta` son opcionales. El campo `tipo` vale `DIRECTA` por defecto (`apps/api/prisma/schema.prisma:MeroAsignacion`).
- `MeroCaptura` pertenece a una `MeroAsignacion` y registra el usuario que captura en `capturadoPor`.
- `MeroRechazo` pertenece a una `MeroCaptura` y registra el usuario que lo registra en `registradoPor`.
- `MeroResumenBimestral` referencia a un empleado, un área, una subtarea y un modelo.
- `MeroAuditoria` no tiene campos de relación. `usuarioId` y `registroId` son enteros sin clave foránea (`apps/api/prisma/schema.prisma:MeroAuditoria`).
- Los campos `createdBy` de los catálogos y de `MeroEstandar` son enteros sin relación declarada.

## Reglas de borrado

Las claves foráneas declaran `ON DELETE` en las migraciones.

- `RESTRICT`: impide borrar la fila referenciada. Aplica a las relaciones de subtareas, estándares, asignaciones, capturas, rechazos y resúmenes (`apps/api/prisma/migrations/20260219170809_init/migration.sql` y `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql`). En capturas, `capturado_por` y en rechazos, `registrado_por`, también usan `RESTRICT`.
- `SET NULL`: deja el campo en nulo al borrar la fila referenciada. Aplica a `mero_usuarios.area_id`, `mero_asignaciones.encargado_id` y `mero_asignaciones.actividad_indirecta_id`.

## Restricciones e índices

- Restricciones únicas: `MeroEmpleado.idVita` y `MeroEmpleado.uuidQr`, y `MeroUsuario.email` (`apps/api/prisma/schema.prisma:MeroEmpleado`, `apps/api/prisma/schema.prisma:MeroUsuario`).
- Hay 10 índices declarados con `@@index`. Cubren búsquedas por vigencia de estándar, por empleado y fecha, por fecha, por encargado y fecha, por asignación y slot, por fecha de creación de captura, por captura de rechazo, por periodo y área, por periodo y empleado, y por marca de tiempo de auditoría.
- Campos de duración: `MeroAsignacion.duracionMinutos` se escribe al cerrar la asignación, según el comentario del esquema. `MeroResumenBimestral.minutosIndirectos` suma la duración de las asignaciones indirectas del periodo.
- Los campos de hora (`horaInicio`, `horaFin`) son texto de hasta 5 caracteres (`VARCHAR(5)`).
- `MeroAuditoria` guarda `datosAntes` y `datosDespues` como JSON opcional, y la IP en `ip` con hasta 45 caracteres.

## Seguridad

- `MeroUsuario.passwordHash` se guarda en la columna `password_hash`, de 255 caracteres. El esquema no almacena contraseñas en texto plano. El mecanismo de inicio de sesión y de permisos está en [componentes/autenticacion-y-autorizacion.md](autenticacion-y-autorizacion.md).
- `MeroUsuario.rol` usa el enum `Rol` con los valores `ADMIN`, `ENCARGADO` y `CONSULTOR`. Los permisos de cada rol están en [producto/roles.md](../producto/roles.md).

## Límites

- El esquema valida tipos, longitudes, nulabilidad, unicidad y claves foráneas. No valida reglas de negocio.
- El índice de asignaciones por empleado y fecha no es único. El esquema no impide por sí solo dos asignaciones activas del mismo empleado en la misma fecha (`apps/api/prisma/schema.prisma:MeroAsignacion`).
- La tabla de auditoría no tiene claves foráneas. La integridad de `registroId` no la garantiza la base.
- Las columnas `createdBy` no tienen clave foránea.
- Las inconsistencias conocidas del código están en [verdad/errores-conocidos.md](../verdad/errores-conocidos.md). Los límites declarados están en [verdad/limitaciones.md](../verdad/limitaciones.md). El comportamiento observado al ejecutar el sistema está en [verdad/estado-real.md](../verdad/estado-real.md).

## Relación con otros documentos

- Modelo de datos general: [arquitectura/datos.md](../arquitectura/datos.md).
- Configuración de la conexión: [referencia/configuracion.md](../referencia/configuracion.md).
- Arranque local y despliegue: [desarrollo/arrancar.md](../desarrollo/arrancar.md) y [desarrollo/despliegue.md](../desarrollo/despliegue.md).
