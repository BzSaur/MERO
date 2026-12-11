# Inicio y cierre de sesión

**En pocas palabras.** Esta funcionalidad permite entrar y salir de la aplicación web con un correo y una contraseña, y lleva a cada usuario a la pantalla que corresponde a su rol. La web guarda la sesión en el servidor, mientras que la API no guarda sesiones y entrega tokens firmados que emiten y renuevan el acceso a sus servicios. Así se conectan la capa web y la API dentro del control de acceso del sistema.

Esta funcionalidad permite entrar y salir de la aplicación web con email y contraseña. También emite y renueva los tokens JWT que usa la API. La web guarda la sesión en el servidor con express-session. La API no guarda sesiones: entrega tokens firmados.

Los roles que intervienen son ADMIN, ENCARGADO y CONSULTOR (ver [roles](../roles.md)). El mecanismo general de autenticación y autorización está en [autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md).

## Qué hace

- Muestra la pantalla de login y envía el email y la contraseña al API de autenticación (`apps/web/routes/auth.js:70`, `apps/web/routes/auth.js:81`).
- Guarda en la sesión web el usuario y su token de acceso tras un login válido (`apps/web/routes/auth.js:84`, `apps/web/routes/auth.js:85`).
- Redirige a cada usuario a la pantalla de su rol (`apps/web/routes/auth.js:93`). Los roles están descritos en [roles](../roles.md).
- Destruye la sesión web al cerrar sesión (`apps/web/routes/auth.js:40`).
- Emite un par de tokens JWT en el login de la API y lo renueva en `POST /auth/refresh` (`apps/api/src/auth/auth.controller.ts:9`, `apps/api/src/auth/auth.controller.ts:15`).
- Controla el acceso a las rutas web por sesión y por rol (`apps/web/middleware/auth.js:2`, `apps/web/middleware/auth.js:11`).

## Casos de uso

### CU-201 Iniciar sesión en la web

- **Actor:** usuario con cuenta en la tabla de usuarios (ADMIN, ENCARGADO o CONSULTOR).
- **Objetivo:** entrar a la pantalla de su rol.
- **Flujo:**
  1. `GET /login` muestra la vista `auth/login` (`apps/web/routes/auth.js:69`, `apps/web/routes/auth.js:70`).
  2. `POST /login` envía `email` y `password` a `{API}/auth/login` (`apps/web/routes/auth.js:77`, `apps/web/routes/auth.js:81`).
  3. El API valida el usuario y la contraseña (`apps/api/src/auth/auth.service.ts:20`, `apps/api/src/auth/auth.service.ts:28`).
  4. La web regenera el identificador de sesión y guarda el usuario con su token (`apps/web/routes/auth.js:84`, `apps/web/routes/auth.js:85`).
  5. La web redirige según el rol (`apps/web/routes/auth.js:93`).
- **Resultado:** sesión web activa con `req.session.user` y redirección a la pantalla del rol. Un CONSULTOR llega a `/consultor` (`apps/web/routes/auth.js:93`).

### CU-202 Cerrar sesión en la web

- **Actor:** usuario con sesión web.
- **Objetivo:** terminar la sesión.
- **Flujo:**
  1. La petición llega a `GET /logout` o `GET /auth/logout` (`apps/web/routes/auth.js:105`, `apps/web/routes/auth.js:106`).
  2. Se destruye la sesión, se borra la cookie `connect.sid` con path `/` y se redirige a `/login` (`apps/web/routes/auth.js:40`).
- **Resultado:** la sesión queda destruida. Si no hay sesión, la cookie se borra y se redirige a `/login` sin mensaje (`apps/web/routes/auth.js:35`). Si `destroy` termina con error, la cookie se borra igual y se añade un mensaje flash de error (`apps/web/routes/auth.js:40`).

### CU-203 Obtener tokens en la API

- **Actor:** cliente de la API que envía email y contraseña.
- **Objetivo:** recibir un accessToken y un refreshToken.
- **Flujo:**
  1. El cliente envía `POST /auth/login` con el cuerpo tipado como `LoginDto` (`apps/api/src/auth/auth.controller.ts:9`, `apps/api/src/auth/auth.controller.ts:11`; `apps/api/src/auth/dto/login.dto.ts`).
  2. `AuthService.login` busca el usuario y valida la contraseña (`apps/api/src/auth/auth.service.ts:20`, `apps/api/src/auth/auth.service.ts:28`).
  3. Se emiten los tokens mediante `AuthService.generateTokens` (`apps/api/src/auth/auth.service.ts:33`).
- **Resultado:** respuesta 200 con los datos del usuario (id, nombre, email, rol, areaId) y los tokens (`apps/api/src/auth/auth.service.ts:36`).

### CU-204 Renovar tokens en la API

- **Actor:** cliente de la API que posee un refreshToken.
- **Objetivo:** obtener un par de tokens nuevo a partir del refreshToken.
- **Flujo:**
  1. El cliente envía `POST /auth/refresh` con el campo `refreshToken` (`apps/api/src/auth/auth.controller.ts:15`, `apps/api/src/auth/auth.controller.ts:17`).
  2. `AuthService.refresh` verifica el token con `JWT_REFRESH_SECRET` (`apps/api/src/auth/auth.service.ts:refresh`).
  3. Busca el usuario por `payload.sub` (`apps/api/src/auth/auth.service.ts:refresh`).
  4. Emite un par de tokens mediante `AuthService.generateTokens` (`apps/api/src/auth/auth.service.ts:generateTokens`).
- **Resultado:** respuesta 200 con el par de tokens emitido. Si la verificación o la búsqueda del usuario no se completan, la respuesta es 401 con `Token de refresco inválido` (`apps/api/src/auth/auth.service.ts:refresh`).

### CU-205 Acceder a una ruta restringida por rol

- **Actor:** usuario autenticado cuyo rol figura o no en la lista de la ruta.
- **Objetivo:** entrar a una ruta protegida por `requireRole`.
- **Flujo:**
  1. `requireRole` comprueba que exista `req.session.user` (`apps/web/middleware/auth.js:11`).
  2. Compara `req.session.user.rol` con la lista de roles permitidos (`apps/web/middleware/auth.js:15`).
  3. Si el rol no figura, responde 403 y renderiza `errors/403` (`apps/web/middleware/auth.js:16`).
- **Resultado:** si el rol figura, se llama a `next()` (`apps/web/middleware/auth.js:18`). Si no figura, se muestra la página de acceso denegado con título `Acceso denegado`.

## Reglas

| ID | Regla | Evidencia |
|----|-------|-----------|
| RN-201 | La API busca el usuario por email exacto en `meroUsuario`. Valida la contraseña con bcrypt contra `passwordHash`. Si falla cualquiera de los dos pasos, responde 401 `Credenciales inválidas`. | `apps/api/src/auth/auth.service.ts:login` |
| RN-202 | El accessToken se firma con el payload `{sub, email, rol}` y con la configuración de `JwtService` registrada en el módulo. | `apps/api/src/auth/auth.service.ts:generateTokens` |
| RN-203 | El refreshToken se firma con `JWT_REFRESH_SECRET`. Su expiración viene de `JWT_REFRESH_EXPIRES_IN` y, si esa variable no está definida, es `7d`. | `apps/api/src/auth/auth.service.ts:generateTokens` |
| RN-204 | El refresco verifica el refreshToken con `JWT_REFRESH_SECRET` y busca el usuario por `sub`. Si estos pasos no se completan, responde 401 `Token de refresco inválido`. | `apps/api/src/auth/auth.service.ts:refresh`, `apps/api/src/auth/auth.controller.ts:15` |
| RN-205 | Tras un login válido, la web regenera el identificador de sesión y después guarda el usuario. | `apps/web/routes/auth.js:84`, `apps/web/routes/auth.js:85` |
| RN-206 | La web guarda en `req.session.user` los datos devueltos por el API más el campo `token` con el accessToken. | `apps/web/routes/auth.js:85` |
| RN-207 | Tras guardar la sesión, la web redirige por rol: ADMIN a `/admin`, ENCARGADO a `/encargado`, CONSULTOR a `/consultor`. Cualquier otro rol va a `/`. | `apps/web/routes/auth.js:93` |
| RN-208 | `GET /login` con sesión de usuario redirige a la pantalla del rol de esa sesión. Si el rol no tiene pantalla, redirige a `/`. | `apps/web/routes/auth.js:70` |
| RN-209 | El cierre de sesión destruye la sesión, borra la cookie `connect.sid` y redirige a `/login`. | `apps/web/routes/auth.js:40` |
| RN-210 | Si fallan `regenerate` o `save` durante el login, el error se registra en consola y se redirige a `/login` con mensaje flash. | `apps/web/routes/auth.js:87` |
| RN-211 | `requireAuth` deja continuar si existe `req.session.user`. Si no existe, registra el flash `Inicia sesión para continuar` y redirige a `/login`. | `apps/web/middleware/auth.js:2`, `apps/web/middleware/auth.js:6` |
| RN-212 | `requireRole` responde 403 con la vista `errors/403` si el rol de la sesión no está en la lista. Llama a `next()` si sí está. | `apps/web/middleware/auth.js:15`, `apps/web/middleware/auth.js:16`, `apps/web/middleware/auth.js:18` |
| RN-213 | Ambos endpoints POST de la API responden 200. | `apps/api/src/auth/auth.controller.ts:10` |
| RN-214 | El login web continúa a la pantalla propia de ADMIN, ENCARGADO y CONSULTOR. Otros roles van a `/`. | `apps/web/routes/auth.js:93` |

## Mensajes al usuario

| Situación | Mensaje | Evidencia |
|-----------|---------|-----------|
| El API responde 401 con mensaje | El mensaje del API (por ejemplo `Credenciales inválidas`) | `apps/web/routes/auth.js:52`, `apps/api/src/auth/auth.service.ts:login` |
| El API responde 401 sin mensaje | `Credenciales incorrectas` | `apps/web/routes/auth.js:52` |
| El API responde otro código HTTP | El mensaje del API, o `Error de autenticación (HTTP status)` si no trae mensaje. Los mensajes en arreglo se unen con coma. | `apps/web/routes/auth.js:52` |
| Error de red `ECONNREFUSED`, `ENOTFOUND` o `ETIMEDOUT` | `No se pudo conectar con el API de autenticación.` | `apps/web/routes/auth.js:62` |
| Otro error de red | Mensaje genérico de inicio de sesión | `apps/web/routes/auth.js:62` |

Las rutas `GET /login` y `POST /login` usan `/` como destino cuando el rol no tiene pantalla. `GET /` usa `/login` en ese caso (`apps/web/routes/auth.js:110`, `apps/web/routes/auth.js:108`). Las inconsistencias del código se listan en [errores conocidos](../../verdad/errores-conocidos.md).

## Dónde vive en cada capa

| Capa | Símbolo | Evidencia |
|------|---------|-----------|
| Vista | Pantalla `auth/login` | `apps/web/views/auth/login.ejs`, `apps/web/routes/auth.js:70` |
| Enrutador web | Rutas `GET /login`, `POST /login`, `GET /logout`, `GET /auth/logout`, `GET /` | `apps/web/routes/auth.js:69`, `apps/web/routes/auth.js:77`, `apps/web/routes/auth.js:105`, `apps/web/routes/auth.js:106`, `apps/web/routes/auth.js:108` |
| Middleware web | `requireAuth`, `requireRole` | `apps/web/middleware/auth.js:2`, `apps/web/middleware/auth.js:11` |
| Controlador API | `AuthController.login` (`POST /auth/login`), `AuthController.refresh` (`POST /auth/refresh`) | `apps/api/src/auth/auth.controller.ts:9`, `apps/api/src/auth/auth.controller.ts:15` |
| Validación de entrada | `LoginDto` | `apps/api/src/auth/dto/login.dto.ts` |
| Servicio API | `AuthService.login`, `AuthService.refresh`, `AuthService.generateTokens` | `apps/api/src/auth/auth.service.ts:login`, `apps/api/src/auth/auth.service.ts:refresh`, `apps/api/src/auth/auth.service.ts:generateTokens` |
| Base de datos | Consulta `findUnique` sobre `meroUsuario` | `apps/api/src/auth/auth.service.ts:login` |
| Tareas programadas | Ninguna en este flujo | [tareas](../../referencia/tareas.md) |

Los endpoints de este flujo están en [endpoints](../../referencia/endpoints.md). La variable `API_URL` está en [configuración](../../referencia/configuracion.md). Las entidades usadas están en [entidades](../../referencia/entidades.md) y en el [modelo de datos](../../componentes/modelo-de-datos-prisma.md).

## Mecanismo de sesión y tokens

- **Web.** La sesión se guarda en el servidor de la web con express-session. La cookie es `connect.sid`. El identificador de sesión se regenera en cada login válido (`apps/web/routes/auth.js:84`).
- **API.** La API no guarda sesión en el servidor. El cliente recibe del login el accessToken y el refreshToken (`apps/api/src/auth/auth.controller.ts:9`). El refresco usa el refreshToken para obtener un par de tokens (`apps/api/src/auth/auth.controller.ts:15`).
- **URL del API.** La web toma la URL de `API_URL`. Si no está definida, usa `http://localhost:3000/api` (`apps/web/routes/auth.js:81`).
- **Contraseñas.** Se comparan con bcrypt contra `passwordHash` (`apps/api/src/auth/auth.service.ts:login`).

## Límites

- El login compara el email de forma exacta con el valor guardado en `meroUsuario` (`apps/api/src/auth/auth.service.ts:login`).
- El refreshToken dura 7 días si `JWT_REFRESH_EXPIRES_IN` no está definida (`apps/api/src/auth/auth.service.ts:generateTokens`).
- El accessToken se firma con la configuración de `JwtService` registrada en el módulo (`apps/api/src/auth/auth.service.ts:generateTokens`).
- La web continúa a la pantalla propia de tres roles: ADMIN, ENCARGADO y CONSULTOR (`apps/web/routes/auth.js:93`).
- `requireAuth` decide solo con la existencia de `req.session.user` y no consulta la tabla de usuarios (`apps/web/middleware/auth.js:2`).
- El comportamiento del login y del refresco bajo carga, al reiniciar el servidor y con varias instancias se describe en [estado real](../../verdad/estado-real.md).
- Las limitaciones generales del sistema están en [limitaciones](../../verdad/limitaciones.md).

## Documentos relacionados

- [Administración de usuarios](administracion-de-usuarios.md): alta y edición de las cuentas que usa este inicio de sesión.
- [Manual del administrador](../manuales/admin.md), [manual del encargado](../manuales/encargado.md) y [manual del consultor](../manuales/consultor.md): uso de la pantalla de login por rol.
- [Aplicación web con Express y EJS](../../componentes/aplicacion-web-express-y-ejs.md) y [API principal con NestJS](../../componentes/api-principal-nestjs.md): contexto de cada capa.
