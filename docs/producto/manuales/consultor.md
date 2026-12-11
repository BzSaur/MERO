# Manual del rol CONSULTOR

**En pocas palabras.** Este manual explica las tareas del rol CONSULTOR en la aplicación web, un rol que solo lee información y no modifica datos. Desde el panel del día y el histórico de métricas, el consultor revisa indicadores de producción y puede filtrar el histórico por rango de fechas, área, subtarea o modelo. Inicia y cierra sesión con el mecanismo común del sistema.

Este manual describe las tareas que el rol CONSULTOR realiza en la aplicación web. El rol solo consulta información: el panel y el histórico leen métricas y catálogos, y no escriben en ninguna entidad (`apps/web/routes/consultor.js:consultor`).

El sistema tiene tres roles: ADMIN, ENCARGADO y CONSULTOR. El detalle de cada rol está en [roles](../roles.md).

## Qué puede ver el rol CONSULTOR

El rol CONSULTOR tiene acceso a dos pantallas.

| Pantalla | Ruta | Vista | Cita |
|---|---|---|---|
| Panel del día | `/consultor` | `consultor/dashboard` | `apps/web/routes/consultor.js:GET /consultor` |
| Histórico de métricas | `/consultor/historico` | `consultor/historico` | `apps/web/routes/consultor.js:GET /consultor/historico` |

Las dos rutas aceptan los roles ADMIN y CONSULTOR (`apps/web/routes/consultor.js:GET /consultor`). Las rutas de `/admin` y de `/encargado` piden otros roles, por lo que no forman parte de la vista del rol CONSULTOR. El mapa completo de rutas por rol está en [autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md).

El mecanismo de inicio y cierre de sesión se describe en [inicio y cierre de sesión](../funcionalidades/inicio-y-cierre-de-sesion.md).

## Iniciar sesión

Pasos:

1. Abre la ruta `/login` de la aplicación web (`apps/web/routes/auth.js:GET /login`).
2. Escribe tu correo y tu contraseña en el formulario de la pantalla `auth/login` (`apps/web/views/auth/login.ejs`).
3. Envía el formulario con el botón de inicio de sesión.

Resultado esperado: el sistema valida tus datos con el API de autenticación y crea la sesión web (`apps/web/routes/auth.js:POST /login`). Después te redirige a `/consultor`, la pantalla de inicio del rol CONSULTOR (`apps/web/routes/auth.js:POST /login`).

Si ya tienes una sesión iniciada y abres `/login`, el sistema te envía a la pantalla de tu rol (`apps/web/routes/auth.js:GET /login`).

## Ver el panel del día

Pasos:

1. Entra en `/consultor` o inicia sesión para llegar a esa ruta.
2. Revisa la pantalla `consultor/dashboard`.

El panel usa como fecha de consulta el día actual en la zona horaria America/Mexico_City (`apps/web/routes/consultor.js:29`). No tiene filtros: siempre muestra la fecha de hoy.

Resultado esperado: la pantalla muestra las métricas por hora del día de hoy, las asignaciones activas y el catálogo de áreas. La ruta pide estos tres datos en paralelo (`apps/web/routes/consultor.js:32-36`) y los entrega a la vista (`apps/web/routes/consultor.js:38`). Las métricas por hora provienen de `GET /metricas/hora` (`apps/web/routes/consultor.js:33`).

## Consultar el histórico

Esta pantalla muestra las métricas históricas de un rango de fechas. La abren los roles ADMIN y CONSULTOR (`apps/web/routes/consultor.js:24`).

Pasos:

1. Abre `/consultor/historico` (`apps/web/routes/consultor.js:49`).
2. Indica la fecha de inicio (`desde`) y la fecha de fin (`hasta`) del rango.
3. Opcionalmente, elige un área, una subtarea o un modelo.

Reglas de los filtros:

- Si falta `desde` o `hasta`, ese extremo toma la fecha de hoy. Cada extremo se resuelve por separado (`apps/web/routes/consultor.js:55`).
- Los filtros `areaId`, `subtareaId` y `modeloId` se envían a la consulta solo si llegan en la query string. Si no se eligen, la consulta no restringe por ese campo (`apps/web/routes/consultor.js:58`).
- Las listas de áreas, subtareas y modelos vienen de los catálogos del sistema (`apps/web/routes/consultor.js:65`). Ver [mantenimiento de catálogos](../funcionalidades/mantenimiento-de-catalogos.md).

Resultado: la consulta llama a `GET /metricas/historico`, que acepta `desde`, `hasta`, `areaId`, `subtareaId` y `modeloId` (`apps/web/routes/consultor.js:65`; `apps/api/src/metricas/metricas.controller.ts:48`). La vista `consultor/historico` recibe los filtros con las fechas ya resueltas (`apps/web/routes/consultor.js:77`).

El detalle de los indicadores está en [tableros de métricas y consulta histórica](../funcionalidades/tableros-de-metricas-y-consulta-historica.md).

## Cerrar sesión

Pasos:

1. Abre la ruta `/logout` o `/auth/logout`. Ambas rutas cierran la sesión (`apps/web/routes/auth.js:GET /logout`).

Resultado esperado: el sistema destruye la sesión, borra la cookie de sesión y te envía a `/login` (`apps/web/routes/auth.js:GET /logout`).

Si no hay una sesión activa, el sistema borra la cookie y te envía a `/login` (`apps/web/routes/auth.js:GET /logout`).

## Errores frecuentes

| Qué ves | Causa | Cita |
|---|---|---|
| "Credenciales incorrectas" en el login | El API de autenticación rechaza el correo o la contraseña. | `apps/web/routes/auth.js:POST /login` |
| "No se pudo conectar con el API de autenticación." | La aplicación web no alcanza el API de autenticación. | `apps/web/routes/auth.js:POST /login` |
| Una página de otro rol no se abre | La ruta pide otro rol. Ver [autenticación y autorización](../../componentes/autenticacion-y-autorizacion.md). | `apps/web/routes/admin.js:GET /admin`, `apps/web/routes/encargado.js:GET /encargado` |
| El histórico muestra solo el día de hoy | No indicaste `desde` o `hasta`. Ese extremo toma la fecha de hoy. | `apps/web/routes/consultor.js:GET /consultor/historico` |
| El histórico no aplica un área, subtarea o modelo | El filtro no llegó en la consulta. Sin filtro, la consulta no restringe por ese campo. | `apps/web/routes/consultor.js:GET /consultor/historico` |
| Error de la aplicación al consultar el panel o el histórico | El backend devolvió un error y la aplicación lo muestra con el manejador de errores de Express. | `apps/web/routes/consultor.js:GET /consultor` |

Para el comportamiento de la aplicación web ante errores, ver [aplicación web (Express y EJS)](../../componentes/aplicacion-web-express-y-ejs.md). Las inconsistencias conocidas del código se listan en [errores conocidos](../../verdad/errores-conocidos.md) y las limitaciones en [limitaciones](../../verdad/limitaciones.md).

## Documentos relacionados

- [Roles](../roles.md): qué puede hacer cada rol.
- [Tableros de métricas y consulta histórica](../funcionalidades/tableros-de-metricas-y-consulta-historica.md): indicadores y consultas.
- [Inicio y cierre de sesión](../funcionalidades/inicio-y-cierre-de-sesion.md): entrada y salida del sistema.
- [Manual del rol ENCARGADO](encargado.md) y [Manual del rol ADMIN](admin.md): tareas de los otros roles.
