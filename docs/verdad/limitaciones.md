# Limitaciones

**En pocas palabras.** Este documento reúne los límites que el sistema impone al uso de sus funciones, organizados por área: inicio de sesión, administración de usuarios, empleados y códigos QR, captura de producción, catálogos, auditoría y tableros de métricas. Sirve para saber qué restricciones aplican a cada operación, como los roles que pueden realizarla, los formatos de datos que acepta y los horarios de captura vigentes. Cada límite indica la funcionalidad a la que pertenece.

Límites que el código impone al uso del sistema.

| ID | Límite | Funcionalidad |
|---|---|---|
| LIM-001 | El login compara el email de forma exacta con el valor guardado (apps/api/src/auth/auth.service.ts:20). | Inicio y cierre de sesión |
| LIM-002 | El refreshToken dura por defecto 7 días si JWT_REFRESH_EXPIRES_IN no está definida (apps/api/src/auth/auth.service.ts:67). | Inicio y cierre de sesión |
| LIM-003 | Ambos endpoints POST de la API responden 200 y no 201 (apps/api/src/auth/auth.controller.ts:10). | Inicio y cierre de sesión |
| LIM-004 | El campo refreshToken se tipa como string solo en TypeScript y no tiene validación en el controlador (apps/api/src/auth/auth.controller.ts:17). | Inicio y cierre de sesión |
| LIM-005 | La web envía las credenciales al API cuya URL sale de API_URL o de http://localhost:3000/api (apps/web/routes/auth.js:81). | Inicio y cierre de sesión |
| LIM-006 | El inicio de sesión web solo permite continuar a los roles ADMIN, ENCARGADO y CONSULTOR con pantalla propia (apps/web/routes/auth.js:93). | Inicio y cierre de sesión |
| LIM-007 | La lista de usuarios no admite filtros ni paginación en la API (apps/api/src/usuarios/usuarios.controller.ts:30, apps/api/src/usuarios/usuarios.controller.ts:31). | Administración de usuarios |
| LIM-008 | El identificador de usuario se convierte a entero y un valor no numérico es rechazado antes de llegar al servicio (apps/api/src/usuarios/usuarios.controller.ts:35, apps/api/src/usuarios/usuarios.controller.ts:36). | Administración de usuarios |
| LIM-009 | El areaId solo aplica al rol ENCARGADO en el panel, tanto en alta como en edición (apps/web/routes/admin.js:335, apps/web/routes/admin.js:377). | Administración de usuarios |
| LIM-010 | El acceso a las pantallas de usuarios está limitado al rol ADMIN (apps/web/routes/admin.js:266). | Administración de usuarios |
| LIM-011 | La sincronización programada se ejecuta cada 5 minutos (apps/api/src/empleados/vita-sync.service.ts:79). | Gestión de empleados y códigos QR |
| LIM-012 | El id de detalle y de imagen QR debe ser un entero; otro valor se rechaza (apps/api/src/empleados/empleados.controller.ts:30). | Gestión de empleados y códigos QR |
| LIM-013 | La hoja de QR admite tamaño 2 o 2.5 pulgadas y formato pdf o html, con html por defecto (apps/web/routes/admin.js:644). | Gestión de empleados y códigos QR |
| LIM-014 | Si falta la dependencia de PDF se lanza PDF_EXPORT_DEPENDENCY_MISSING y se redirige con aviso para usar la impresión HTML (apps/web/routes/admin.js:152). | Gestión de empleados y códigos QR |
| LIM-015 | La fecha de hoy del tablero y el nombre del PDF usan UTC, mientras que la hora de generación de la hoja usa America/Mexico_City (apps/web/routes/admin.js:271). | Gestión de empleados y códigos QR |
| LIM-016 | uuidQr debe tener formato UUID y areaId, subtareaId y modeloId deben ser enteros, sin rango mínimo. | Asignación de actividades por escaneo QR |
| LIM-017 | El id de empleado en GET /asignaciones/empleado/:empleadoId debe ser entero. | Asignación de actividades por escaneo QR |
| LIM-018 | El id de asignación en GET /asignaciones/:id y PATCH /asignaciones/:id/finalizar debe ser entero. | Asignación de actividades por escaneo QR |
| LIM-019 | El panel muestra el calendario de captura: domingo sin horario, sábado 08:00-13:00 y lunes a viernes 08:00-20:00. | Asignación de actividades por escaneo QR |
| LIM-020 | Calendario de captura: domingo sin slots, sábado de 08:00 a 13:00 y lunes a viernes de 08:00 a 20:00 (apps/web/routes/encargado.js:75). | Captura de producción y registro de rechazos |
| LIM-021 | Solo se ofrece el último slot válido anterior a la hora actual como capturable (apps/web/routes/encargado.js:90). | Captura de producción y registro de rechazos |
| LIM-022 | Cantidad de rechazo: entero distinto de cero (apps/web/routes/encargado.js:470). | Captura de producción y registro de rechazos |
| LIM-023 | Identificadores de consulta de capturas y rechazos: enteros, rechazados si no lo son (apps/api/src/capturas/capturas.controller.ts:31, apps/api/src/rechazos/rechazos.controller.ts:30). | Captura de producción y registro de rechazos |
| LIM-024 | Las escrituras de todos los catálogos están limitadas al rol ADMIN (apps/api/src/catalogos/areas.controller.ts:25, apps/api/src/catalogos/estandares.controller.ts:26). | Mantenimiento de catálogos |
| LIM-025 | Los identificadores de ruta deben ser enteros; cualquier valor no numérico es rechazado por ParseIntPipe (apps/api/src/catalogos/areas.controller.ts:36). | Mantenimiento de catálogos |
| LIM-026 | La búsqueda de vigente exige subtareaId y modeloId presentes y enteros (apps/api/src/catalogos/estandares.controller.ts:44). | Mantenimiento de catálogos |
| LIM-027 | El listado completo de actividades indirectas, con inactivas, es exclusivo de ADMIN (apps/api/src/catalogos/actividades-indirectas.controller.ts:41). | Mantenimiento de catálogos |
| LIM-028 | No se declaran topes de longitud ni formatos de texto en los resúmenes; los DTO de alta y edición no se incluyen en lo recibido. | Mantenimiento de catálogos |
| LIM-029 | El límite de resultados por defecto es 100 y no se aplica ningún tope máximo en el controlador (apps/api/src/auditoria/auditoria.controller.ts:26). | Consulta de auditoría |
| LIM-030 | Solo se auditan cuatro métodos HTTP: POST, PATCH, PUT y DELETE (apps/api/src/auditoria/auditoria.interceptor.ts:31). | Consulta de auditoría |
| LIM-031 | Cuatro fragmentos de URL quedan excluidos del registro (apps/api/src/auditoria/auditoria.interceptor.ts:36). | Consulta de auditoría |
| LIM-032 | usuarioId y limit están tipados como number, pero no hay conversión explícita desde los query params de texto (apps/api/src/auditoria/auditoria.controller.ts:17). | Consulta de auditoría |
| LIM-033 | El registro de tabla depende de la forma de la URL y no del nombre de entidad (apps/api/src/auditoria/auditoria.interceptor.ts:54). | Consulta de auditoría |
| LIM-034 | La sección web de consultor no permite elegir otra fecha para el panel: siempre usa el día actual en America/Mexico_City. | Tableros de métricas y consulta histórica |
| LIM-035 | Si el histórico no recibe desde o hasta, el rango por defecto es un solo día (la fecha de hoy). | Tableros de métricas y consulta histórica |
| LIM-036 | Los parámetros fecha, desde y hasta se tipan como string sin validación de formato en el controlador. | Tableros de métricas y consulta histórica |
| LIM-037 | Los parámetros areaId, subtareaId y modeloId se tipan como number y no tienen pipe de conversión visible en el controlador. | Tableros de métricas y consulta histórica |
| LIM-038 | El stream SSE no admite parámetros de filtrado. | Tableros de métricas y consulta histórica |
