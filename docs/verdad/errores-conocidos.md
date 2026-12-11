# Errores conocidos

**En pocas palabras.** Este documento reúne las inconsistencias que el código del sistema muestra, descritas como hechos y sin juzgarlas. Sirve de registro para quien lee el sistema desde el código y necesita saber dónde dos partes se comportan de forma distinta. Cada entrada indica qué ocurre, en qué punto del código y qué evidencia lo respalda.

Inconsistencias que el código muestra, descritas como hechos. Si dos partes del sistema se comportan distinto, se describen las dos.

| ID | Qué pasa | Dónde | Evidencia |
|---|---|---|---|
| INC-001 | El mismo campo de estado se escribe desde varios archivos, cada uno con su propia lógica. | `apps/api/src/seed.ts:250` | MeroUsuario.rol (2 archivos): apps/api/src/seed.ts:250, apps/api/src/seed.ts:263, apps/api/src/usuarios/usuarios.service.ts:30 |
