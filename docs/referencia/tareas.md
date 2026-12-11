# Tareas programadas

**En pocas palabras.** Lo que el sistema hace por su cuenta, según un horario, sin que nadie lo pida desde la interfaz.

Tareas que el sistema ejecuta por horario.

| Tarea | Dónde |
|---|---|
| '0 2 * * *', { name: 'cierre_nocturno', timeZone: 'UTC' } | `apps/api/src/limpieza/limpieza.service.ts:15` |
| '0 8 1 1,3,5,7,9,11 *', { name: 'limpieza_bimestral', timeZone: 'UTC' } | `apps/api/src/limpieza/limpieza.service.ts:52` |
| CronExpression.EVERY_5_MINUTES | `apps/api/src/empleados/vita-sync.service.ts:79` |
