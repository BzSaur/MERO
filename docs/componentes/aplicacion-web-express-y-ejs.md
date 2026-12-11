# Aplicación web (Express y EJS)

**En pocas palabras.** La aplicación web es la capa de pantallas del sistema: muestra a cada rol sus tableros, formularios y listados en el navegador. Controla el acceso a cada sección con una sesión iniciada con las credenciales del usuario, pero no guarda datos propios, porque toda lectura y escritura la resuelve la API principal.

Este componente es la capa de pantallas del sistema. Sirve las vistas EJS de cada rol, controla el acceso a las rutas con middleware de sesión y reenvía las operaciones a la API principal. No accede a la base de datos. Toda lectura y escritura de entidades pasa por la API, como se describe en [componentes/api-principal-nestjs.md](api-principal-nestjs.md).

## Responsabilidad

- Mostrar las pantallas de acceso, tableros, captura, asignación, catálogos, usuarios, empleados y auditoría según el rol de la sesión.
- Proteger cada grupo de rutas con `requireAuth` o `requireRole`. Ver [Control de acceso por ruta](#control-de-acceso-por-ruta).
- Crear la sesión web tras un login válido y guardar en ella el usuario y su token de acceso.
- Traducir las respuestas de la API en vistas, redirecciones o mensajes flash.

No aplica reglas de negocio propias. Las validaciones de dominio y los cálculos viven en la API. Las reglas de cada funcionalidad están en [producto/funcionalidades](../producto/funcionalidades/) y los contratos de módulo en [componentes](./).

## Dónde vive

El código está en la carpeta `apps/web/`:

| Elemento | Ruta |
|---|---|
| Arranque, configuración de sesión, helpers y montaje de routers | `apps/web/app.js` |
| Middleware de acceso | `apps/web/middleware/auth.js` |
| Router de autenticación | `apps/web/routes/auth.js` |
| Router de administrador | `apps/web/routes/admin.js` |
| Router de encargado | `apps/web/routes/encargado.js` |
| Router de consultor | `apps/web/routes/consultor.js` |
| Vistas por rol | `apps/web/views/admin/`, `apps/web/views/encargado/`, `apps/web/views/consultor/`, `apps/web/views/auth/`, `apps/web/views/errors/` |

El servidor se llama MERO en el código. El arranque está en `apps/web/app.js` y escucha en el puerto `WEB_PORT`, con 4000 como valor por defecto. El archivo no indica host de escucha.

## Entradas

| Entrada | Descripción | Cita |
|---|---|---|
| Peticiones HTTP del navegador | GET y POST a las rutas de la tabla de control de acceso. | `apps/web/routes/auth.js`, `apps/web/routes/admin.js`, `apps/web/routes/encargado.js`, `apps/web/routes/consultor.js` |
| Cookie de sesión `connect.sid` | Identifica la sesión. Se marca `httpOnly` y `sameSite` lax. | `apps/web/app.js` (configuración de sesión) |
| Formularios de login | Envían `email` y `password` a la API de autenticación. | `apps/web/routes/auth.js:81` |
| Respuestas de la API REST | Datos que se muestran en las vistas o que se usan para redirigir. | `apps/web/routes/admin.js:8` (función `api()`) |
| Variables de entorno | Configuran la URL de la API, la sesión, la cookie y el puerto. Ver [referencia/configuracion.md](../referencia/configuracion.md). | `apps/web/app.js:12`, `apps/web/app.js:20`, `apps/web/app.js:129` |

Variables que lee este componente: `API_URL`, `APP_NAME`, `JWT_SECRET`, `WEB_PORT`, `WEB_SESSION_COOKIE_SECURE` y `WEB_SESSION_MAX_AGE_MINUTES`. Los valores no se documentan aquí. Las inconsistencias de lectura de algunas de ellas están en [verdad/errores-conocidos.md](../verdad/errores-conocidos.md).

## Salidas

| Salida | Cuándo | Cita |
|---|---|---|
| Páginas HTML renderizadas con EJS | Respuesta a cada ruta de pantalla. | `apps/web/routes/consultor.js` (render de `consultor/dashboard` y `consultor/historico`), `apps/web/routes/encargado.js`, `apps/web/routes/admin.js` |
| Redirecciones | Tras login, logout, error de permisos o resultado de una operación. | `apps/web/routes/auth.js:93`, `apps/web/middleware/auth.js:11` |
| Página 403 | Usuario autenticado sin el rol de la ruta. Usa la vista `errors/403` con título "Acceso denegado". | `apps/web/middleware/auth.js:15` |
| Página 404 | Ruta no reconocida. Usa la vista `errors/404`. | `apps/web/app.js:121` |
| Página 500 | Error no controlado. Usa la vista `errors/500`. | `apps/web/app.js` (manejador de errores) |
| Descargas | PNG de QR por empleado y hoja de QR en PDF o HTML. | `apps/web/routes/admin.js:608`, `apps/web/routes/admin.js:644` |
| Mensajes flash | Texto de éxito o error que se muestra en la siguiente pantalla. | `apps/web/app.js:67`, `apps/web/middleware/auth.js:2` |

Las respuestas de la API que el componente consume se listan en [referencia/endpoints.md](../referencia/endpoints.md).

## Dependencias

Dependencias de ejecución declaradas en el código:

- **express**: enrutado, montaje de routers y manejo de errores. Usado en `apps/web/app.js` y en cada router.
- **express-session**: sesión con cookie y regeneración del identificador. Configurado en `apps/web/app.js`.
- **connect-flash**: mensajes flash. Usado en `apps/web/app.js:67` y en los routers.
- **dotenv**: carga de variables de entorno en `apps/web/app.js`.
- **axios**: cliente HTTP hacia la API. Usado en `apps/web/routes/auth.js` y en los routers.
- **EJS**: motor de vistas. Configurado en `apps/web/app.js`.
- **pdfkit**: opcional. Se carga con `require` dinámico al generar PDF. Si no está instalado, la impresión cambia a HTML. Ver `apps/web/routes/admin.js:152`.

Dependencias de red:

- **API principal**: la URL base sale de `API_URL`. Cada router tiene un valor por defecto si falta la variable: `apps/web/routes/auth.js` usa `http://localhost:3000/api` y `apps/web/routes/consultor.js:9` usa `http://mero-api:3000/api`.
- **Token de sesión**: cada llamada a la API reenvía el token guardado en `req.session.user.token`. Ver [Mecanismo de sesión](#mecanismo-de-sesión-y-acceso).

Este componente depende de la API para cualquier dato de negocio. Si la API no responde, la pantalla muestra el error que devuelve el router. Los detalles de conexión y de servicio de la API están en [componentes/api-principal-nestjs.md](api-principal-nestjs.md).

## Mecanismo de sesión y acceso

1. El usuario envía email y contraseña a `POST /login`. El router reenvía las credenciales a `POST {API}/auth/login` (`apps/web/routes/auth.js:81`).
2. Si el login es válido, el router regenera el identificador de sesión antes de guardar el usuario (`apps/web/routes/auth.js:84`).
3. La sesión guarda `req.session.user` con los datos devueltos por la API y el token de acceso como campo `token` (`apps/web/routes/auth.js:85`).
4. El router redirige según el rol: ADMIN a `/admin`, ENCARGADO a `/encargado` y CONSULTOR a `/consultor` (`apps/web/routes/auth.js:93`). Otro rol redirige a `/`.
5. La sesión dura lo que indica `WEB_SESSION_MAX_AGE_MINUTES`. Si el valor no es un número mayor que cero, dura 10 minutos (`apps/web/app.js:13`). La sesión se renueva en cada respuesta (`apps/web/app.js:51`).
6. En cada petición, `res.locals.user` toma `req.session.user` para las vistas (`apps/web/app.js:67`). El helper `hasRole` compara el rol sin distinguir mayúsculas (`apps/web/app.js:79`).
7. El cierre de sesión destruye la sesión, borra la cookie `connect.sid` y redirige a `/login` (`apps/web/routes/auth.js:40`).

La autenticación se describe en detalle en [componentes/autenticacion-y-autorizacion.md](autenticacion-y-autorizacion.md) y en [producto/funcionalidades/inicio-y-cierre-de-sesion.md](../producto/funcionalidades/inicio-y-cierre-de-sesion.md).

## Control de acceso por ruta

El middleware define dos funciones (`apps/web/middleware/auth.js`):

- `requireAuth` deja pasar la petición si existe `req.session.user`. Si no existe, registra el mensaje flash "Inicia sesión para continuar" y redirige a `/login` (`apps/web/middleware/auth.js:2`).
- `requireRole(...roles)` aplica la misma comprobación de sesión. Después compara `req.session.user.rol` con la lista de roles. Si el rol está en la lista, la petición continúa (`apps/web/middleware/auth.js:18`). Si no está, responde con estado 403 y la vista `errors/403` (`apps/web/middleware/auth.js:15`).

Los tres roles del sistema son ADMIN, ENCARGADO y CONSULTOR. Su descripción está en [producto/roles.md](../producto/roles.md).

| Grupo de rutas | Roles permitidos | Cita |
|---|---|---|
| `/`, `/login`, `/logout`, `/auth/logout` | Sin `requireRole`. `GET /login` redirige si ya hay sesión. | `apps/web/routes/auth.js:70`, `apps/web/routes/auth.js:108` |
| `/admin` y subrutas | ADMIN. Se aplica a todo el router. | `apps/web/routes/admin.js:266` |
| `/encargado` y subrutas | ADMIN, ENCARGADO. Se aplica a todo el router. | `apps/web/routes/encargado.js:18` |
| `/consultor` y subrutas | ADMIN, CONSULTOR. Se aplica a todo el router. | `apps/web/routes/consultor.js:24` |

Dentro de `/encargado`, el alcance se limita al área del usuario cuando su rol es ENCARGADO (`apps/web/routes/encargado.js:40`). ADMIN ve todas las áreas.

## Rutas que el componente sirve

Este componente define las rutas de pantalla y de formulario. Las rutas de la API que consume están en [referencia/endpoints.md](../referencia/endpoints.md).

- **Autenticación**: `GET /login`, `POST /login`, `GET /logout`, `GET /auth/logout`, `GET /` (`apps/web/routes/auth.js`).
- **Administrador**: tablero, usuarios, empleados con descarga e impresión de QR, catálogos de áreas, subtareas, modelos, estándares y actividades indirectas, y auditoría (`apps/web/routes/admin.js`). Cada área funcional se describe en su página de [componentes](./) y en [producto/funcionalidades](../producto/funcionalidades/).
- **Encargado**: tablero, captura de producción, asignación por escaneo y rechazos, con sus variantes AJAX (`apps/web/routes/encargado.js`).
- **Consultor**: tablero y consulta histórica con filtros por fecha, área, subtarea y modelo (`apps/web/routes/consultor.js`).

Las vistas que se renderizan son las de `apps/web/views/auth/`, `apps/web/views/admin/`, `apps/web/views/encargado/`, `apps/web/views/consultor/` y `apps/web/views/errors/`. Las páginas de error son `errors/404`, `errors/403` y `errors/500`.

## Límites

- **Sin datos propios**: el componente no lee ni escribe entidades. Toda escritura pasa por la API. Ver `apps/web/routes/admin.js:8`.
- **Zona horaria**: las fechas de tableros y de nombres de archivo usan UTC en algunos puntos y America/Mexico_City en otros. Ver `apps/web/routes/admin.js:271` y `apps/web/routes/encargado.js:109`.
- **Puerto por defecto**: sin `WEB_PORT`, el servidor usa el puerto 4000 (`apps/web/app.js:129`).

Las inconsistencias del código están en [verdad/errores-conocidos.md](../verdad/errores-conocidos.md). Las restricciones de diseño están en [verdad/limitaciones.md](../verdad/limitaciones.md). Lo que exige ejecutar el sistema está en [verdad/estado-real.md](../verdad/estado-real.md).

## Enlaces relacionados

- [componentes/api-principal-nestjs.md](api-principal-nestjs.md): API que consume este componente.
- [componentes/autenticacion-y-autorizacion.md](autenticacion-y-autorizacion.md): mecanismo de login y roles.
- [arquitectura/contenedores.md](../arquitectura/contenedores.md): lugar de este componente en el despliegue.
- [referencia/configuracion.md](../referencia/configuracion.md): variables de entorno.
- [producto/roles.md](../producto/roles.md): roles y permisos por pantalla.
