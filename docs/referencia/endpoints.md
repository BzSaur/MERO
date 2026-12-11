# Endpoints

**En pocas palabras.** Todas las direcciones que el sistema atiende por HTTP y qué se necesita para usar cada una. Es la referencia para quien integra otro sistema o revisa permisos.

Endpoints HTTP que responde el sistema, ordenados por ruta: 54 en total. Roles es lo que exige cada ruta, heredado del montaje y de la propia ruta; "cualquier usuario autenticado" es una ruta tras el inicio de sesión sin rol.

| Método | Ruta | Roles | Funcionalidad | Dónde | Atiende |
|---|---|---|---|---|---|
| GET | `/` | cualquier usuario autenticado | Inicio y cierre de sesión | `apps/web/routes/auth.js:108` |  |
| GET | `/admin` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:269` |  |
| GET | `/admin/auditoria` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:1091` |  |
| GET | `/admin/catalogos/actividades-indirectas` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:1037` |  |
| POST | `/admin/catalogos/actividades-indirectas` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:1047` |  |
| POST | `/admin/catalogos/actividades-indirectas/:id/editar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:1061` |  |
| POST | `/admin/catalogos/actividades-indirectas/:id/eliminar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:1079` |  |
| GET | `/admin/catalogos/areas` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:791` |  |
| POST | `/admin/catalogos/areas` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:800` |  |
| POST | `/admin/catalogos/areas/:id/editar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:814` |  |
| POST | `/admin/catalogos/areas/:id/eliminar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:829` |  |
| GET | `/admin/catalogos/estandares` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:963` |  |
| POST | `/admin/catalogos/estandares` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:983` |  |
| POST | `/admin/catalogos/estandares/:id/editar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:1010` |  |
| POST | `/admin/catalogos/estandares/:id/eliminar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:1025` |  |
| GET | `/admin/catalogos/modelos` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:913` |  |
| POST | `/admin/catalogos/modelos` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:922` |  |
| POST | `/admin/catalogos/modelos/:id/editar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:936` |  |
| POST | `/admin/catalogos/modelos/:id/eliminar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:951` |  |
| GET | `/admin/catalogos/subtareas` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:841` |  |
| POST | `/admin/catalogos/subtareas` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:859` |  |
| POST | `/admin/catalogos/subtareas/:id/editar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:885` |  |
| POST | `/admin/catalogos/subtareas/:id/eliminar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:901` |  |
| GET | `/admin/empleados` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:431` |  |
| GET | `/admin/empleados/:id(\d+)` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:440` |  |
| GET | `/admin/empleados/:id(\d+)/qr-descargar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:608` |  |
| POST | `/admin/empleados/enviar-qr` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:770` |  |
| GET | `/admin/empleados/imprimir-qr-hoja` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:746` | `apps/web/routes/admin.js:renderPrintQrSheet` |
| POST | `/admin/empleados/imprimir-qr-hoja` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:745` | `apps/web/routes/admin.js:renderPrintQrSheet` |
| POST | `/admin/empleados/sync` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:748` |  |
| GET | `/admin/usuarios` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:308` |  |
| POST | `/admin/usuarios` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:331` |  |
| POST | `/admin/usuarios/:id` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:367` |  |
| GET | `/admin/usuarios/:id/editar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:347` |  |
| POST | `/admin/usuarios/:id/eliminar` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:419` |  |
| GET | `/admin/usuarios/nuevo` | ADMIN | Administración de usuarios | `apps/web/routes/admin.js:317` |  |
| GET | `/auth/logout` | cualquier usuario autenticado | Inicio y cierre de sesión | `apps/web/routes/auth.js:106` | `apps/web/routes/auth.js:destroySession` |
| GET | `/consultor` | ADMIN, CONSULTOR | Tableros de métricas y consulta histórica | `apps/web/routes/consultor.js:27` |  |
| GET | `/consultor/historico` | ADMIN, CONSULTOR | Tableros de métricas y consulta histórica | `apps/web/routes/consultor.js:49` |  |
| GET | `/encargado` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:164` | `apps/web/routes/encargado.js:renderDashboard` |
| GET | `/encargado/asignar` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:246` |  |
| POST | `/encargado/asignar/:id/finalizar` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:439` |  |
| POST | `/encargado/asignar/scan` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:304` |  |
| POST | `/encargado/asignar/scan-indirecta` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:411` |  |
| POST | `/encargado/asignar/scan-unified` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:349` |  |
| GET | `/encargado/captura` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:170` |  |
| POST | `/encargado/captura` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:225` |  |
| POST | `/encargado/captura/ajax` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:488` |  |
| GET | `/encargado/dashboard` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:165` | `apps/web/routes/encargado.js:renderDashboard` |
| POST | `/encargado/rechazos` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:464` |  |
| POST | `/encargado/rechazos/ajax` | ADMIN, ENCARGADO | Asignación de actividades por escaneo QR | `apps/web/routes/encargado.js:499` |  |
| GET | `/login` | cualquier usuario autenticado | Inicio y cierre de sesión | `apps/web/routes/auth.js:69` |  |
| POST | `/login` | cualquier usuario autenticado | Inicio y cierre de sesión | `apps/web/routes/auth.js:77` |  |
| GET | `/logout` | cualquier usuario autenticado | Inicio y cierre de sesión | `apps/web/routes/auth.js:105` | `apps/web/routes/auth.js:destroySession` |
