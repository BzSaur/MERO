# Administración de usuarios

**En pocas palabras.** La administración de usuarios permite dar de alta, consultar, editar y dar de baja las cuentas del sistema. Solo el rol de administrador puede realizar estas operaciones, ya sea desde el panel web o directamente desde la API. El panel no guarda datos: reenvía cada acción a la API, que valida el acceso y delega en el servicio que aplica los cambios.

## Qué hace

La funcionalidad permite dar de alta, consultar, editar y dar de baja usuarios del sistema. Se opera desde el panel de administración (`apps/web/routes/admin.js`) o directamente contra la API (`apps/api/src/usuarios/usuarios.controller.ts`). Solo el rol ADMIN accede a estas operaciones. Los tres roles del sistema son ADMIN, ENCARGADO y CONSULTOR ([roles](../roles.md)).

El panel no guarda datos. Reenvía cada operación a la API con el token de sesión del usuario (`apps/web/routes/admin.js:8`). La API valida el token y el rol antes de delegar en el servicio (ver [autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md) y [API principal](../../componentes/api-principal-nestjs.md)).

## Casos de uso

### CU-101 Alta de usuario desde el panel

Un usuario con rol ADMIN crea un usuario con nombre, correo, contraseña, rol y, si aplica, área.

Pasos:
1. Abre el formulario de alta en `GET /admin/usuarios/nuevo` (`apps/web/routes/admin.js:317`).
2. Envía `POST /admin/usuarios`. El campo `areaId` se incluye solo si el rol es ENCARGADO (`apps/web/routes/admin.js:331`, `apps/web/routes/admin.js:335`).
3. El panel reenvía el alta como `POST /usuarios` mediante el helper `api` (`apps/web/routes/admin.js:api`).
4. La API recibe el cuerpo como `CreateUsuarioDto` (`apps/api/src/usuarios/usuarios.controller.ts:25`, `apps/api/src/usuarios/usuarios.controller.ts:26`).
5. El controlador delega en `UsuariosService.create` (`apps/api/src/usuarios/usuarios.service.ts:UsuariosService`).

Efecto: el usuario queda creado. El panel muestra la respuesta de la API (`apps/web/routes/admin.js:338`).

### CU-102 Consulta del listado de usuarios desde el panel

Un usuario con rol ADMIN consulta la lista de usuarios del sistema.

Pasos:
1. Abre el tablero en `GET /admin/usuarios` (`apps/web/routes/admin.js:308`).
2. El panel llama a `GET /usuarios` mediante el helper `api` (`apps/web/routes/admin.js:310`).
3. La API devuelve el resultado de `UsuariosService.findAll` (`apps/api/src/usuarios/usuarios.controller.ts:30`, `apps/api/src/usuarios/usuarios.controller.ts:31`).

Efecto: la vista `apps/web/views/admin/usuarios/index.ejs` muestra la lista completa que entrega el servicio.

### CU-103 Edición de usuario desde el panel

Un usuario con rol ADMIN cambia los datos de un usuario existente.

Pasos:
1. Abre el formulario de edición en `GET /admin/usuarios/:id/editar` (`apps/web/routes/admin.js:347`).
2. Envía `POST /admin/usuarios/:id`. Si el rol es ENCARGADO, se envía `areaId`. Con cualquier otro rol informado, se envía `areaId` en null (`apps/web/routes/admin.js:367`, `apps/web/routes/admin.js:377`).
3. El panel reenvía `PATCH /usuarios/:id` mediante el helper `api` (`apps/web/routes/admin.js:383`).
4. La API convierte `id` a entero y recibe el cuerpo como `UpdateUsuarioDto` (`apps/api/src/usuarios/usuarios.controller.ts:40`).

Efecto: `UsuariosService.update` modifica el usuario (`apps/api/src/usuarios/usuarios.service.ts:UsuariosService`).

### CU-104 Baja de usuario desde el panel

Un usuario con rol ADMIN da de baja un usuario desde el tablero.

Pasos:
1. Envía `POST /admin/usuarios/:id/eliminar` desde el tablero (`apps/web/routes/admin.js:419`).
2. El panel reenvía `DELETE /usuarios/:id` mediante el helper `api` (`apps/web/routes/admin.js:421`).
3. La API convierte `id` a entero y delega en `UsuariosService.remove` (`apps/api/src/usuarios/usuarios.controller.ts:45`).

Efecto: `UsuariosService.remove` ejecuta la baja. El tipo de baja lo define ese servicio (`apps/api/src/usuarios/usuarios.controller.ts:46`).

### CU-105 Consulta del listado por API

Lo ejecuta un cliente de la API con un JWT de un usuario con rol ADMIN.

`GET /usuarios` pasa el control de autenticación y de rol del controlador (`apps/api/src/usuarios/usuarios.controller.ts:UsuariosController`) y llama a `UsuariosService.findAll` sin parámetros (`apps/api/src/usuarios/usuarios.controller.ts:30`).

Efecto: la respuesta es lo que entrega el servicio.

### CU-106 Consulta de un usuario por identificador desde la API

Lo ejecuta un cliente de la API con un JWT de un usuario con rol ADMIN.

`GET /usuarios/:id` convierte `id` a entero con `ParseIntPipe` y llama a `UsuariosService.findOne` (`apps/api/src/usuarios/usuarios.controller.ts:35`).

Efecto: la respuesta es lo que devuelve `findOne`. El panel no usa esta ruta. Sus llamadas a `/usuarios` están en `apps/web/routes/admin.js:310`, `apps/web/routes/admin.js:338`, `apps/web/routes/admin.js:383` y `apps/web/routes/admin.js:421`.

## Reglas

### RN-101 Acceso al panel

Todas las rutas del router del panel exigen el rol ADMIN. El router aplica `requireRole('ADMIN')` a todas sus rutas (`apps/web/routes/admin.js:266`). Las pantallas de usuarios quedan dentro de ese control.

### RN-102 Acceso a la API

Todas las rutas del controlador exigen autenticación JWT y el rol ADMIN. `UsuariosController` aplica la guarda de autenticación JWT y la guarda de roles, y declara el rol ADMIN a nivel de clase (`apps/api/src/usuarios/usuarios.controller.ts:UsuariosController`). Los roles ENCARGADO y CONSULTOR no acceden a estas rutas.

### RN-103 El panel reenvía las operaciones

Cada operación de usuarios se reenvía a la API con el token de sesión del usuario (`apps/web/routes/admin.js:api`). Las escrituras las hace el servicio de la API (`apps/api/src/usuarios/usuarios.service.ts:UsuariosService`).

### RN-104 Área en el alta

En el panel, `areaId` se envía en el alta solo si el rol es ENCARGADO (`apps/web/routes/admin.js:335`). Con los roles ADMIN o CONSULTOR, el campo no se envía.

### RN-105 Área en la edición

En el panel, la edición envía `areaId` si el rol es ENCARGADO. Con cualquier otro rol informado, envía `areaId` en null (`apps/web/routes/admin.js:377`).

### RN-106 Identificador numérico

La API convierte el identificador de usuario a entero en consulta, edición y baja (`apps/api/src/usuarios/usuarios.controller.ts:35`, `apps/api/src/usuarios/usuarios.controller.ts:40`, `apps/api/src/usuarios/usuarios.controller.ts:45`). Un valor no numérico lo rechaza `ParseIntPipe`, que no deja pasar la llamada al servicio (`apps/api/src/usuarios/usuarios.controller.ts:36`).

### RN-107 Listado sin filtros

La consulta del listado no recibe parámetros ni aplica paginación. Devuelve lo que entrega `UsuariosService.findAll` (`apps/api/src/usuarios/usuarios.controller.ts:30`, `apps/api/src/usuarios/usuarios.controller.ts:31`).

### RN-108 Alta delegada en el servicio

`POST /usuarios` recibe el cuerpo como `CreateUsuarioDto` y lo pasa a `UsuariosService.create` (`apps/api/src/usuarios/usuarios.controller.ts:25`, `apps/api/src/usuarios/usuarios.controller.ts:26`). El DTO está en `apps/api/src/usuarios/dto/create-usuario.dto.ts`.

### RN-109 Edición delegada en el servicio

`PATCH /usuarios/:id` recibe el cuerpo como `UpdateUsuarioDto` y lo pasa a `UsuariosService.update` (`apps/api/src/usuarios/usuarios.controller.ts:40`). El DTO está en `apps/api/src/usuarios/dto/update-usuario.dto.ts`.

### RN-110 Baja delegada en el servicio

`DELETE /usuarios/:id` pasa el identificador a `UsuariosService.remove` (`apps/api/src/usuarios/usuarios.controller.ts:45`). La regla de la baja está en el servicio, no en el controlador (`apps/api/src/usuarios/usuarios.controller.ts:46`).

## Dónde vive en cada capa

| Capa | Ubicación |
|---|---|
| Panel: tablero | `apps/web/routes/admin.js:308` |
| Panel: formulario de alta | `apps/web/routes/admin.js:317` |
| Panel: formulario de edición | `apps/web/routes/admin.js:347` |
| Panel: vistas | `apps/web/views/admin/usuarios/index.ejs`, `apps/web/views/admin/usuarios/form.ejs` |
| Panel: scripts de cliente | `apps/web/public/js/usuarios.js`, `apps/web/public/js/usuarios-form-alerts.js` |
| API: controlador | `apps/api/src/usuarios/usuarios.controller.ts:UsuariosController` |
| API: DTOs | `apps/api/src/usuarios/dto/create-usuario.dto.ts:CreateUsuarioDto`, `apps/api/src/usuarios/dto/update-usuario.dto.ts:UpdateUsuarioDto` |
| API: servicio | `apps/api/src/usuarios/usuarios.service.ts:UsuariosService` |
| API: control de autenticación y de rol | Se aplica en `apps/api/src/usuarios/usuarios.controller.ts:UsuariosController`. |
| Datos | Entidad Usuario, en [entidades](../../referencia/entidades.md). Los campos de alta y edición se envían desde `apps/web/routes/admin.js:api`. |

Las rutas de esta funcionalidad se listan en [endpoints](../../referencia/endpoints.md).

## Límites

- La lista de usuarios no admite filtros ni paginación en la API (`apps/api/src/usuarios/usuarios.controller.ts:30`, `apps/api/src/usuarios/usuarios.controller.ts:31`).
- Un identificador no numérico lo rechaza `ParseIntPipe` (`apps/api/src/usuarios/usuarios.controller.ts:36`).
- El área solo aplica al rol ENCARGADO en el panel, en alta y en edición (`apps/web/routes/admin.js:335`, `apps/web/routes/admin.js:377`).
- El tipo de baja (física o lógica) lo define `UsuariosService.remove`, no el controlador (`apps/api/src/usuarios/usuarios.controller.ts:46`).
- Los límites generales del sistema están en [limitaciones](../../verdad/limitaciones.md).
- El comportamiento con altas, ediciones y bajas simultáneas, con volumen real de datos y con bajas sobre datos reales se describe en [estado real](../../verdad/estado-real.md).
- Las inconsistencias del código se registran en [errores conocidos](../../verdad/errores-conocidos.md).

## Documentos relacionados

- [Roles](../roles.md)
- [Manual del administrador](../manuales/admin.md)
- [Autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md)
- [Aplicación web (Express y EJS)](../../componentes/aplicacion-web-express-y-ejs.md)
- [API principal (NestJS)](../../componentes/api-principal-nestjs.md)
