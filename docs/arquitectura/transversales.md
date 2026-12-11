# Transversales: autenticación, permisos, errores, configuración y logs

**En pocas palabras.** Este documento describe los mecanismos que comparten la API principal y la aplicación web: cómo se identifica a cada usuario, qué rol se exige para acceder a cada parte del sistema, cómo se informan los errores y de dónde se leen la configuración y los registros. La identificación combina tokens firmados que emite la API con una sesión que la aplicación web guarda en el navegador. Sirve como punto de partida para entender la seguridad y el comportamiento común antes de revisar cada componente.

Este documento describe los mecanismos que comparten la API principal y la aplicación web: cómo se identifica un usuario, qué rol exige cada ruta, cómo responde el sistema ante un error, de dónde lee su configuración y qué registra. El flujo de pantallas está en [inicio y cierre de sesión](../producto/funcionalidades/inicio-y-cierre-de-sesion.md). Los componentes se describen en [autenticación y autorización](../componentes/autenticacion-y-autorizacion.md).

## Autenticación

El sistema usa dos capas. La API emite tokens JWT firmados y no guarda sesiones. La aplicación web guarda la sesión del navegador con express-session y guarda en ella el token de acceso que recibe de la API.

### Emisión de tokens en la API

- `POST /auth/login` recibe email y contraseña. Busca al usuario por email exacto y compara la contraseña con bcrypt contra el hash guardado. Si falla cualquiera de las dos comprobaciones, responde con `UnauthorizedException` y el mensaje "Credenciales inválidas" (`apps/api/src/auth/auth.service.ts:login`). El límite de la comparación exacta del email está en [LIM-001](../verdad/limitaciones.md).
- Un token de acceso y un token de refresco llevan el mismo payload: `sub` (id del usuario), `email` y `rol` (`apps/api/src/auth/auth.service.ts:generateTokens`).
- El token de acceso se firma con `JWT_SECRET` y dura `JWT_EXPIRES_IN`, con 8h por defecto (`apps/api/src/auth/auth.module.ts`).
- El token de refresco se firma con `JWT_REFRESH_SECRET` y dura `JWT_REFRESH_EXPIRES_IN`, con 7d por defecto (`apps/api/src/auth/auth.service.ts:generateTokens`). Ver [LIM-002](../verdad/limitaciones.md).
- `POST /auth/refresh` recibe el `refreshToken` en el cuerpo. Verifica la firma con `JWT_REFRESH_SECRET`, vuelve a buscar al usuario por `sub` y emite un par de tokens nuevo. Si la verificación o la búsqueda fallan, responde "Token de refresco inválido" (`apps/api/src/auth/auth.service.ts:refresh`, `apps/api/src/auth/auth.controller.ts`).

La API valida las rutas protegidas con `JwtAuthGuard`, que extiende `AuthGuard('jwt')` (`apps/api/src/auth/guards/jwt-auth.guard.ts`). La estrategia JWT se registra como proveedor en `apps/api/src/auth/auth.module.ts`.

### Inicio de sesión en la aplicación web

El flujo de la web está en `apps/web/routes/auth.js`:

1. `POST /login` reenvía email y contraseña a `API_URL` + `/auth/login`. Si `API_URL` no está definida, usa `http://localhost:3000/api`.
2. Si la API responde bien, la web regenera la sesión (`regenerateSession`), guarda en `req.session.user` los datos del usuario y el `accessToken` recibido, y persiste la sesión (`saveSession`). Regenerar la sesión en cada inicio evita reutilizar un identificador de sesión anterior.
3. La web redirige según el rol: `ADMIN` a `/admin`, `ENCARGADO` a `/encargado` y `CONSULTOR` a `/consultor` (constante `ROLE_HOME` en `apps/web/routes/auth.js`).
4. `GET /login` redirige al panel del rol si ya existe `req.session.user`.

### Cierre de sesión y ruta raíz

- `GET /logout` y `GET /auth/logout` llaman a `destroySession`. Esa función destruye la sesión, borra la cookie `connect.sid` con path `/` y redirige a `/login`. Si la destrucción falla, guarda un mensaje flash de error. `/auth/logout` es un alias para las vistas que usan esa ruta (`apps/web/routes/auth.js:destroySession`).
- `GET /` redirige a `/login` si no hay usuario en sesión, y al panel del rol si lo hay (`apps/web/routes/auth.js`).

La duración de la sesión web la fija `WEB_SESSION_MAX_AGE_MINUTES` (`apps/web/app.js:12`). La marca de cookie segura la fija `WEB_SESSION_COOKIE_SECURE` (declarada en `.env.example:22`).

## Permisos

Hay dos barreras independientes: una en la aplicación web y otra en la API. Cada una comprueba el rol por su cuenta.

### En la aplicación web

El archivo `apps/web/middleware/auth.js` exporta dos middleware:

- `requireAuth` exige que exista `req.session.user`. Si no existe, guarda el mensaje flash "Inicia sesión para continuar" y redirige a `/login`.
- `requireRole(...roles)` hace lo mismo y, además, comprueba que `req.session.user.rol` esté en la lista. Si no está, responde HTTP 403 con la vista `errors/403` y el título "Acceso denegado" (`apps/web/middleware/auth.js:requireRole`).

El rol de la sesión proviene de la respuesta de `/auth/login` y se guarda en el momento de iniciar sesión (`apps/web/routes/auth.js:login`).

### En la API

- El decorador de roles se lee con `Reflector` desde el manejador y desde la clase (`apps/api/src/auth/guards/roles.guard.ts:RolesGuard`).
- Si la ruta no declara roles, `RolesGuard` permite el paso. Si declara roles, permite el paso solo cuando `user.rol` está en esa lista (`apps/api/src/auth/guards/roles.guard.ts:canActivate`).
- Las rutas que no piden rol son las que solo exige el inicio de sesión. Su detalle está en [endpoints](../referencia/endpoints.md).

### Roles

Son tres: `ADMIN`, `ENCARGADO` y `CONSULTOR`. Su descripción y el número de rutas que pide cada uno están en [roles](../producto/roles.md). El campo `rol` se escribe desde más de un archivo, según [INC-001](../verdad/errores-conocidos.md).

## Errores

### En la API

Los errores de autenticación salen como `UnauthorizedException` de NestJS. Los mensajes que produce el código de autenticación son "Credenciales inválidas" y "Token de refresco inválido" (`apps/api/src/auth/auth.service.ts`).

### En la aplicación web

`resolveLoginError` en `apps/web/routes/auth.js` traduce el fallo de la llamada a la API en un mensaje para el usuario, con este orden:

- Si la API responde 401, muestra el mensaje de la API o "Credenciales incorrectas".
- Si la API responde con otro estado HTTP, muestra el mensaje de la API o "Error de autenticación (HTTP n)".
- Si no hay respuesta por `ECONNREFUSED`, `ENOTFOUND` o `ETIMEDOUT`, muestra "No se pudo conectar con el API de autenticación.".
- En cualquier otro caso, muestra "No se pudo iniciar sesión. Intenta de nuevo.".

Si falla la creación de la sesión web, la ruta muestra "No se pudo iniciar sesión. Intenta de nuevo." y vuelve a `/login`. Los mensajes viajan como flash y se muestran en la pantalla de login. El acceso sin sesión o sin rol usa los mensajes y la vista 403 descritos en [Permisos](#permisos).

## Configuración

Las variables se leen del entorno. Esta tabla solo recoge las que usan la autenticación, la sesión y el registro. La lista completa, con su lugar de lectura, está en [configuración](../referencia/configuracion.md).

| Variable | Efecto en este mecanismo | Dónde |
|---|---|---|
| `JWT_SECRET` | Firma el token de acceso | `apps/api/src/auth/auth.module.ts` |
| `JWT_EXPIRES_IN` | Vida del token de acceso, 8h por defecto | `apps/api/src/auth/auth.module.ts` |
| `JWT_REFRESH_SECRET` | Firma y verifica el token de refresco | `apps/api/src/auth/auth.service.ts` |
| `JWT_REFRESH_EXPIRES_IN` | Vida del token de refresco, 7d por defecto | `apps/api/src/auth/auth.service.ts:generateTokens` |
| `API_URL` | Dirección de la API que usa la web para iniciar sesión | `apps/web/routes/auth.js` |
| `WEB_SESSION_MAX_AGE_MINUTES` | Duración de la sesión web | `apps/web/app.js:12` |
| `WEB_SESSION_COOKIE_SECURE` | Marca de la cookie de sesión web | `.env.example:22` |
| `NODE_ENV` | Entorno de ejecución de la API | `apps/api/src/app.module.ts:26` |
| `LOG_LEVEL` | Nivel de registro | `.env.example:58` |

Los valores reales viven en el entorno de cada instalación y no se documentan aquí.

## Logs

- La aplicación web registra con `console.error` en dos puntos de `apps/web/routes/auth.js:login`: cuando falla la creación de la sesión web, y cuando falla la llamada de la web a la API. En el segundo caso el registro incluye el código de error, el estado HTTP y el cuerpo de la respuesta.
- `LOG_LEVEL` figura en `.env.example:58`. Las demás variables de registro y su lectura están en [configuración](../referencia/configuracion.md).

## Documentos relacionados

- [Autenticación y autorización (componente)](../componentes/autenticacion-y-autorizacion.md)
- [API principal (NestJS)](../componentes/api-principal-nestjs.md)
- [Aplicación web (Express y EJS)](../componentes/aplicacion-web-express-y-ejs.md)
- [Roles](../producto/roles.md)
- [Endpoints](../referencia/endpoints.md)
- [Configuración](../referencia/configuracion.md)
- [Errores conocidos](../verdad/errores-conocidos.md)
- [Limitaciones](../verdad/limitaciones.md)
