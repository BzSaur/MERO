# Limpieza programada

**En pocas palabras.** Este componente ejecuta tareas automáticas de mantenimiento dentro de la API principal, que se disparan por horario sin intervención de nadie. Una tarea diaria cierra las asignaciones que siguen abiertas, y otra, cada dos meses, genera un resumen del periodo y elimina los registros operativos y de auditoría más antiguos. Así mantiene acotado el volumen de datos de las operaciones MERO.

## Responsabilidad

El componente ejecuta dos tareas automáticas definidas en `apps/api/src/limpieza/limpieza.service.ts:LimpiezaService`. Ambas usan el decorador `Cron` de `@nestjs/schedule` (`apps/api/src/limpieza/limpieza.service.ts:2`) y trabajan con la hora UTC del servidor.

| Tarea | Cuándo corre | Qué hace |
|---|---|---|
| `cierre_nocturno` | Todos los días a las 02:00 UTC (`apps/api/src/limpieza/limpieza.service.ts:15`) | Cierra todas las asignaciones con `activa` en true, sin filtrar por fecha (`apps/api/src/limpieza/limpieza.service.ts:20`). |
| `limpieza_bimestral` | Día 1 de enero, marzo, mayo, julio, septiembre y noviembre, a las 08:00 UTC (`apps/api/src/limpieza/limpieza.service.ts:52`) | Genera el resumen del periodo y borra registros antiguos. |

La lista de tareas y su programación se describe en [referencia/tareas.md](../referencia/tareas.md).

## Cierre nocturno

La tarea toma todas las `MeroAsignacion` con `activa = true`, sin filtrar por fecha. Para cada una:

- Fija `activa = false`.
- Fija `horaFin = "20:00"` (`apps/api/src/limpieza/limpieza.service.ts:20-37`).

La tarea no escribe `duracionMinutos` (`apps/api/src/limpieza/limpieza.service.ts:38-39`).

El cierre usa la misma escritura de `activa` y `horaFin` que el módulo de asignaciones al terminar una actividad (`apps/api/src/asignaciones/asignaciones.service.ts:113`, `apps/api/src/asignaciones/asignaciones.service.ts:127-128`, `apps/api/src/asignaciones/asignaciones.service.ts:144`, `apps/api/src/asignaciones/asignaciones.service.ts:212`, `apps/api/src/asignaciones/asignaciones.service.ts:227-228`). Ver [componentes/asignaciones.md](asignaciones.md).

## Limpieza bimestral

### Fechas de corte

Se calculan a partir de la fecha de ejecución (`apps/api/src/limpieza/limpieza.service.ts:56-66`):

- `corte60` es hoy menos 60 días.
- `corte90` es hoy menos 90 días.
- El periodo del resumen va desde `corte60` menos 62 días hasta `corte60` menos 1 día.

### Orden de ejecución

La tarea ejecuta tres pasos en este orden (`apps/api/src/limpieza/limpieza.service.ts:68-71`):

1. Genera el resumen del periodo.
2. Borra los registros operativos con fecha anterior a `corte60`.
3. Borra la auditoría anterior a `corte90`.

Si un paso falla, el error se registra y no se relanza (`apps/api/src/limpieza/limpieza.service.ts:73-74`). Los pasos no van en una transacción (`apps/api/src/limpieza/limpieza.service.ts:69-71`).

### Generación del resumen

- Toma solo asignaciones de tipo `DIRECTA` que tengan al menos una captura en el periodo (`apps/api/src/limpieza/limpieza.service.ts:82-104`).
- Omite las asignaciones sin `areaId`, `subtareaId` o `modeloId` (`apps/api/src/limpieza/limpieza.service.ts:82-104`).
- Agrupa por empleado, área, subtarea y modelo (`apps/api/src/limpieza/limpieza.service.ts:118`).
- Suma la cantidad de capturas como piezas y la cantidad de rechazos (`apps/api/src/limpieza/limpieza.service.ts:118-153`).
- Calcula los minutos con `duracionMinutos ?? 0` y las horas activas como minutos entre 60, redondeadas a 2 decimales (`apps/api/src/limpieza/limpieza.service.ts:122-153`).
- Toma `minutosIndirectos` por empleado y área, y lo repite en cada fila de ese grupo (`apps/api/src/limpieza/limpieza.service.ts:152`).
- Escribe una fila nueva en `MeroResumenBimestral` por grupo, con `periodoInicio`, `periodoFin`, `empleadoId`, `areaId`, `subtareaId`, `modeloId`, `totalPiezas`, `totalRechazos` y `minutosIndirec` (`apps/api/src/limpieza/limpieza.service.ts:118-153`).

El detalle de cálculo de cada columna está en [componentes/modelo-de-datos-prisma.md](modelo-de-datos-prisma.md).

### Borrado operativo

Borra las asignaciones de cualquier tipo con fecha anterior a `corte60` (`apps/api/src/limpieza/limpieza.service.ts:165-185`). Por cada asignación borra antes sus rechazos y sus capturas, y después la asignación:

- `MeroRechazo` (`apps/api/src/limpieza/limpieza.service.ts:181`).
- `MeroCaptura` (`apps/api/src/limpieza/limpieza.service.ts:182`).
- `MeroAsignacion` (`apps/api/src/limpieza/limpieza.service.ts:185`).

### Borrado de auditoría

Borra los registros de `MeroAuditoria` con marca de tiempo anterior a `corte90` (`apps/api/src/limpieza/limpieza.service.ts:190-191`).

## Entradas y salidas

**Entradas**

- La hora del servidor, en UTC, que dispara las tareas.
- Las tablas `MeroAsignacion`, `MeroCaptura`, `MeroRechazo` y `MeroAuditoria`, leídas por la limpieza bimestral.

El componente no expone endpoints y no recibe parámetros de petición. El catálogo de endpoints está en [referencia/endpoints.md](../referencia/endpoints.md).

**Salidas**

- Escritura de `MeroAsignacion.activa` (`apps/api/src/limpieza/limpieza.service.ts:36`) y `MeroAsignacion.horaFin` (`apps/api/src/limpieza/limpieza.service.ts:37`) en el cierre nocturno.
- Filas nuevas en `MeroResumenBimestral` (limpieza bimestral).
- Borrado de filas en `MeroRechazo`, `MeroCaptura`, `MeroAsignacion` y `MeroAuditoria` (limpieza bimestral).
- Registros de errores en el log de la aplicación, mediante `Logger` de `@nestjs/common` (`apps/api/src/limpieza/limpieza.service.ts:1`, `apps/api/src/limpieza/limpieza.service.ts:73-74`).

## Dependencias

| Dependencia | Uso | Evidencia |
|---|---|---|
| `PrismaService` | Acceso a la base de datos. | `apps/api/src/prisma/prisma.service.ts` (importado en `apps/api/src/limpieza/limpieza.service.ts:3`) |
| `Cron` de `@nestjs/schedule` | Programación de las dos tareas. | `apps/api/src/limpieza/limpieza.service.ts:2` |
| `Logger` de `@nestjs/common` | Registro de errores. | `apps/api/src/limpieza/limpieza.service.ts:1` |
| Delegados `meroAsignacion`, `meroCaptura`, `meroRechazo`, `meroResumenBimestral` y `meroAuditoria` | Lectura, escritura y borrado de tablas. | `apps/api/src/limpieza/limpieza.service.ts:20`, `:80`, `:128`, `:165`, `:174`, `:181`, `:190` |

Las entidades que toca están en [referencia/entidades.md](../referencia/entidades.md).

## Dónde vive

El componente es un único servicio: `apps/api/src/limpieza/limpieza.service.ts`. Forma parte de la [API principal (NestJS)](api-principal-nestjs.md). Las tareas se ejecutan dentro del mismo proceso de la API.

## Límites

- Solo actúa sobre las tablas del módulo de operaciones MERO. No toca `MeroEmpleado` ni los catálogos.
- Las fechas de corte se calculan en UTC desde la hora de ejecución. No recibe fechas por parámetro (`apps/api/src/limpieza/limpieza.service.ts:56-66`).
- Cada tarea actúa sobre todo el conjunto que cumple la condición. No procesa por lotes.
- El resumen termina en `corte60` menos 1 día, pero el borrado usa `corte60`. Las asignaciones con fecha en esa franja se borran sin pasar por el resumen (`apps/api/src/limpieza/limpieza.service.ts:63-64`, `apps/api/src/limpieza/limpieza.service.ts:165`).
- Las asignaciones abiertas de días anteriores reciben `horaFin = "20:00"` al cerrarse. El cierre no escribe `duracionMinutos`, así que esas asignaciones suman 0 minutos al resumen (`apps/api/src/limpieza/limpieza.service.ts:31`, `apps/api/src/limpieza/limpieza.service.ts:38-39`, `apps/api/src/limpieza/limpieza.service.ts:122`).
- `empleadosCount` vale siempre 1, porque la clave del grupo ya incluye el empleado (`apps/api/src/limpieza/limpieza.service.ts:106`, `apps/api/src/limpieza/limpieza.service.ts:154`).
- Los pasos de borrado y resumen no son atómicos. Cada paso confirma sus cambios por separado, así que un fallo a mitad de la limpieza deja datos parciales (`apps/api/src/limpieza/limpieza.service.ts:69-74`).
- Las pruebas del repositorio cubren métricas y rechazos (`apps/api/src/metricas/metricas.service.spec.ts`, `apps/api/src/rechazos/rechazos.service.spec.ts`). No hay pruebas de este servicio.

Las inconsistencias del código se registran en [verdad/errores-conocidos.md](../verdad/errores-conocidos.md). El comportamiento que exige ejecutar el sistema (concurrencia, volumen, datos reales) está en [verdad/estado-real.md](../verdad/estado-real.md). Las restricciones generales están en [verdad/limitaciones.md](../verdad/limitaciones.md).
