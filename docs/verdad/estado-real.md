# Estado real

**En pocas palabras.** Qué se pudo confirmar leyendo el código y qué solo se sabe con el sistema en marcha. Marca el alcance de toda esta documentación.

Lectura estática del repositorio en el commit `176fa32e8688`.

## Qué se verificó
- Inventario del código: 54 endpoints, 12 entidades, 37 variables de configuración, 0 tareas programadas y 29 vistas.
- Pruebas: 2 archivos con 8 casos. Se leyeron, no se ejecutaron.
- Migraciones de base de datos: 3.
- Funcionalidades revisadas capa por capa: Inicio y cierre de sesión, Administración de usuarios, Gestión de empleados y códigos QR, Asignación de actividades por escaneo QR, Captura de producción y registro de rechazos, Mantenimiento de catálogos, Consulta de auditoría, Tableros de métricas y consulta histórica.

## Código sin uso
Archivos que no se alcanzan desde ninguna entrada del sistema siguiendo sus imports. Lo que contienen no se ejecuta: `apps/web/views/usuarios.js`, `packages/shared/src/constants/horarios.ts`, `packages/shared/src/constants/index.ts`, `packages/shared/src/types/asignacion.dto.ts`, `packages/shared/src/types/captura.dto.ts`, `packages/shared/src/types/empleado.dto.ts`, `packages/shared/src/types/estandar.dto.ts`, `packages/shared/src/types/index.ts`, `packages/shared/src/types/metrica.dto.ts`, `packages/shared/src/types/role.enum.ts`.

## Qué solo se sabe ejecutando el sistema
- El sistema no se ejecutó: lo que depende de tenerlo en marcha queda abajo, por tipo.

### Concurrencia
- Inicio y cierre de sesión: Cómo responde el inicio de sesión ante muchas solicitudes simultáneas del mismo usuario.
- Administración de usuarios: Las altas, ediciones y bajas simultáneas sobre un mismo usuario no se han comprobado en ejecución.
- Asignación de actividades por escaneo QR: El comportamiento ante escaneos simultáneos del mismo empleado no se ha comprobado en ejecución.
- Captura de producción y registro de rechazos: El comportamiento del sistema ante registros simultáneos de capturas o rechazos sobre una misma asignación no se ha comprobado en ejecución.
- Consulta de auditoría: El comportamiento ante escrituras concurrentes que generan registros al mismo tiempo no se ha comprobado.

### Rendimiento
- Asignación de actividades por escaneo QR: El rendimiento de los listados de asignaciones con volumen real de datos no se ha medido.
- Captura de producción y registro de rechazos: Los tiempos de respuesta de las consultas de capturas y rechazos con volumen real de datos no se han medido.
- Mantenimiento de catálogos: El tiempo de respuesta de los listados de catálogo con volumen real de registros no se ha medido.
- Consulta de auditoría: El tiempo de respuesta de la consulta con volúmenes altos de registros no se ha medido.
- Tableros de métricas y consulta histórica: Los tiempos de respuesta de los tableros y del histórico con el volumen real de datos no están medidos.

### Datos reales
- Administración de usuarios: El resultado de una baja sobre datos reales del entorno no se ha observado.
- Mantenimiento de catálogos: El resultado de las bajas sobre datos reales, incluido si quedan registros relacionados en otros módulos, no se ha comprobado en un entorno en marcha.
- Mantenimiento de catálogos: La validación efectiva de los cuerpos de alta y edición con datos reales no se ha ejecutado.
- Consulta de auditoría: El resultado de la consulta sobre datos reales de producción no se ha observado.
- Tableros de métricas y consulta histórica: Los valores que devuelve el backend con datos reales de producción no se han comprobado.

### Entorno
- Inicio y cierre de sesión: La vigencia efectiva de los tokens y la configuración de secretos en el entorno de despliegue.
- Inicio y cierre de sesión: La conducta de la sesión web cuando el servidor se reinicia o hay varias instancias.
- Gestión de empleados y códigos QR: No hay constancia de cómo se comporta el sistema si la sincronización programada y una sincronización manual se ejecutan al mismo tiempo.
- Gestión de empleados y códigos QR: La entrega real de los correos con el QR no se ha observado en un entorno de envío.
- Captura de producción y registro de rechazos: La fecha mostrada en el panel entre las 18:00 y las 24:00 hora de México no se ha observado en el entorno de despliegue.

## Documentación previa que no coincide con el código
- El contrato de API indica como horario de captura de lunes a viernes 08:00–14:00 y 15:00–18:00, con extensión de 18:00 a 19:00 y sin capturas de 14:00 a 15:00. El calendario de captura de la web ofrece de lunes a viernes de 08:00 a 20:00. docs/API_CONTRACTS.txt:92, docs/API_CONTRACTS.txt:122, docs/API_CONTRACTS.txt:125, `apps/web/routes/encargado.js:75`
- El contrato de API indica para los sábados una extensión opcional de 14:00 a 17:00. El calendario de captura de la web ofrece los sábados solo de 08:00 a 13:00. docs/API_CONTRACTS.txt:123, `apps/web/routes/encargado.js:75`
- El contrato de API indica que un escaneo con asignación activa en la misma área la cierra y crea una nueva. En el código, si coinciden encargado, área, subtarea y modelo, se devuelve la asignación activa sin modificarla. docs/API_CONTRACTS.txt:79, `apps/api/src/asignaciones/asignaciones.service.ts:102`, `apps/api/src/asignaciones/asignaciones.service.ts:103`
- El documento de arquitectura describe una sincronización nocturna con VITA por cron, además de la sincronización bajo demanda. El sistema no tiene tareas programadas. docs/ARCHITECTURE.txt:66, `apps/api/src/empleados/vita-sync.service.ts:104`
- El documento de arquitectura presenta el paquete compartido como tipos y constantes usados por la API y la web. Sus archivos de tipos y constantes, incluidos los horarios, son código sin uso: ningún punto de entrada los alcanza. docs/ARCHITECTURE.txt:135, packages/shared/src/constants/horarios.ts, packages/shared/src/types/index.ts, packages/shared/src/index.ts
- El README enumera los módulos de la API sin incluir el de rechazos. La API tiene un módulo de rechazos con alta y consulta por captura y por asignación. `README.md:54`, `apps/api/src/rechazos/rechazos.controller.ts:23`, `apps/api/src/rechazos/rechazos.controller.ts:35`
- Para abrir una asignación por escaneo, el documento de arquitectura indica POST /api/asignaciones y el contrato de API indica POST /api/asignaciones/scan. docs/ARCHITECTURE.txt:59, docs/API_CONTRACTS.txt:75
- La fórmula de eficiencia del documento de arquitectura incluye un factor de antigüedad. La del contrato de API es captura real entre estándar vigente por 100, sin ese factor. docs/ARCHITECTURE.txt:61, docs/API_CONTRACTS.txt:112
- El README indica que el seed inicial se ejecuta automáticamente en la primera instalación. El runbook lo presenta como un paso manual de la primera instalación. `README.md:249`, docs/RUNBOOK.txt:34, docs/RUNBOOK.txt:35
- Los índices de asignaciones y capturas tienen nombres distintos: idx_asignacion_empleado e idx_captura_asignacion en el documento de arquitectura; idx_asignacion_empleado_fecha e idx_captura_asignacion_slot en las notas de esquema. docs/ARCHITECTURE.txt:103, docs/ARCHITECTURE.txt:104, `apps/api/src/schema_notes.txt:14`, `apps/api/src/schema_notes.txt:15`
