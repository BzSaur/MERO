# Manual del rol ADMIN

**En pocas palabras.** Este manual explica cómo el administrador del sistema usa la aplicación web para gestionar usuarios, empleados y sus códigos QR, los catálogos de operación y la consulta de auditoría. También describe el acceso que tiene a las pantallas de encargado y de consultor. Sirve como guía paso a paso que complementa las reglas de cada función descritas en el resto de la documentación.

Este manual describe las tareas del rol ADMIN en la aplicación web. El rol ADMIN usa las pantallas de administración (`/admin`) y también las pantallas de encargado y consultor. Los roles del sistema están descritos en [Roles](../roles.md).

Cada tarea incluye los pasos, el resultado esperado y los errores frecuentes. Las reglas de cada función están en [Administración de usuarios](../funcionalidades/administracion-de-usuarios.md), [Gestión de empleados y códigos QR](../funcionalidades/gestion-de-empleados-y-codigos-qr.md), [Mantenimiento de catálogos](../funcionalidades/mantenimiento-de-catalogos.md), [Consulta de auditoría](../funcionalidades/consulta-de-auditoria.md) y [Tableros de métricas y consulta histórica](../funcionalidades/tableros-de-metricas-y-consulta-historica.md).

## Pantallas del rol ADMIN

El rol ADMIN accede al panel de administración bajo `/admin`. Estas son sus pantallas.

| Pantalla | Ruta | Vista |
|---|---|---|
| Tablero del administrador | `/admin` | `apps/web/views/admin/dashboard.ejs` |
| Usuarios, listado | `/admin/usuarios` | `apps/web/views/admin/usuarios/index.ejs` |
| Usuarios, alta y edición | `/admin/usuarios/nuevo` y `/admin/usuarios/:id/editar` | `apps/web/views/admin/usuarios/form.ejs` |
| Empleados, listado | `/admin/empleados` | `apps/web/views/admin/empleados/index.ejs` |
| Empleados, detalle | `/admin/empleados/:id` | `apps/web/views/admin/empleados/detalle.ejs` |
| Hoja de códigos QR | `/admin/empleados/imprimir-qr-hoja` | `apps/web/views/admin/empleados/print-sheet.ejs` |
| Catálogo de áreas | `/admin/catalogos/areas` | `apps/web/views/admin/catalogos/areas.ejs` |
| Catálogo de subtareas | `/admin/catalogos/subtareas` | `apps/web/views/admin/catalogos/subtareas.ejs` |
| Catálogo de modelos | `/admin/catalogos/modelos` | `apps/web/views/admin/catalogos/modelos.ejs` |
| Catálogo de estándares | `/admin/catalogos/estandares` | `apps/web/views/admin/catalogos/estandares.ejs` |
| Catálogo de actividades indirectas | `/admin/catalogos/actividades-indirectas` | `apps/web/views/admin/catalogos/actividades-indirectas.ejs` |
| Auditoría | `/admin/auditoria` | `apps/web/views/admin/auditoria.ejs` |

El tablero consulta las métricas por hora, las asignaciones activas y las áreas de la API (`apps/web/routes/admin.js:275`, `apps/web/routes/admin.js:276`, `apps/web/routes/admin.js:277`).

### Acceso por rol

- Solo un usuario con rol ADMIN puede abrir las pantallas de `/admin`.
- El rol ADMIN también entra a las pantallas de `/encargado` y de `/consultor`.
- El inicio de sesión se hace en `/login` con correo y contraseña. La web envía estas credenciales a la API de autenticación.
- Tras un login válido, la sesión web guarda los datos del usuario y su token de acceso. Un usuario con rol ADMIN entra al tablero en `/admin`.
- Cada llamada de la web a la API usa ese token.
- Las operaciones de usuarios y de auditoría en la API requieren autenticación y el rol ADMIN. Ver [Permisos por rol](../roles.md) si está disponible en el plan.

## Iniciar y cerrar sesión

### Iniciar sesión

1. Abra `/login` en el navegador.
2. Escriba el correo y la contraseña de la cuenta.
3. Envíe el formulario.

**Resultado esperado.** El sistema guarda los datos de la sesión y abre `/admin`. La redirección sale de `ROLE_HOME` según el rol devuelto por la API (`apps/web/routes/auth.js:93`).

**Errores frecuentes.**

- *"Credenciales incorrectas"*: la API responde 401 (`apps/web/routes/auth.js:52`).
- *"No se pudo conectar con el API de autenticación."*: la web no alcanza la API (`apps/web/routes/auth.js:62`).
- Entrada a otra pantalla: si la cuenta tiene otro rol, el sistema la envía a la pantalla de ese rol o a `/` (`apps/web/routes/auth.js:93`).

### Cerrar sesión

1. Use la opción de cierre de sesión, que llama a `/logout`.

**Resultado esperado.** El sistema destruye la sesión, borra la cookie `connect.sid` y redirige a `/login` (`apps/web/routes/auth.js:40`).

**Error frecuente.** Si la sesión no se puede destruir, aparece un mensaje de error en la pantalla de inicio de sesión (`apps/web/routes/auth.js:40`).

## Revisar el tablero

1. Abra `/admin`.
2. Revise los indicadores por hora, las asignaciones activas y las áreas.

**Resultado esperado.** La pantalla `admin/dashboard` muestra las métricas por hora del día, las asignaciones activas y el catálogo de áreas (`apps/web/routes/admin.js:275`, `apps/web/routes/admin.js:276`, `apps/web/routes/admin.js:277`).

**Error frecuente.** La fecha de hoy del tablero se calcula en UTC. Entre las 18:00 y las 24:00 en México, la fecha puede ser la del día siguiente (`apps/web/routes/admin.js:271`).

## Administrar usuarios

### Crear un usuario

1. Abra `/admin/usuarios` y use la acción de alta.
2. Capture el nombre, el correo, la contraseña y el rol.
3. Si el rol es ENCARGADO, seleccione el área. Con cualquier otro rol, el formulario no envía área (`apps/web/routes/admin.js:335`).
4. Envíe el formulario.

**Resultado.** La web envía el alta a la API con `POST /usuarios` (`apps/web/routes/admin.js:338`). La API la atiende en `apps/api/src/usuarios/usuarios.controller.ts:25`. El usuario aparece en el listado de `/admin/usuarios`.

### Editar un usuario

1. En el listado, abra la edición del usuario (`/admin/usuarios/:id/editar`).
2. Cambie los datos necesarios y envíe el formulario.

**Resultado.** La web envía los cambios con `POST /admin/usuarios/:id` (`apps/web/routes/admin.js:367`). La web llama a `PATCH /usuarios/:id` de la API (`apps/web/routes/admin.js:383`).

**Cambio de rol.** Si el rol es ENCARGADO, se envía el área. Si el rol es otro, el área se envía como nula (`apps/web/routes/admin.js:377`).

### Eliminar un usuario

1. En el listado, use la acción de eliminar del usuario.

**Resultado.** La web envía `POST /admin/usuarios/:id/eliminar` (`apps/web/routes/admin.js:419`). La API llama a `UsuariosService.remove` (`apps/api/src/usuarios/usuarios.controller.ts:45`).

## Consultar empleados y su detalle

1. Abra `/admin/empleados`. La pantalla lista los empleados.
2. Abra un empleado para ver su detalle (`/admin/empleados/:id`).

**Resultado esperado.** El detalle muestra las asignaciones del empleado. Se excluyen las asignaciones de tipo INDIRECTA. El neto de cada captura es la cantidad menos los rechazos, con mínimo cero. La tasa de rechazo es rechazos entre piezas por cien (`apps/web/routes/admin.js:451`).

**Error frecuente.** Si falla la carga del detalle, la descarga del QR usa un nombre genérico y no muestra aviso (`apps/web/routes/admin.js:626`).

## Sincronizar empleados desde VITA

1. En `/admin/empleados`, use la acción de sincronización.

**Resultado esperado.** La web envía `POST /admin/empleados/sync` (`apps/web/routes/admin.js:748`). La API sincroniza primero con VITA y después genera los QR de los empleados activos. La respuesta combina los dos resultados en un solo objeto (`apps/api/src/empleados/empleados.controller.ts:51`, `apps/api/src/empleados/empleados.controller.ts:53`).

Para el detalle del proceso, ver [Gestión de empleados y códigos QR](../funcionalidades/gestion-de-empleados-y-codigos-qr.md).

## Imprimir hojas de códigos QR

1. En `/admin/empleados`, seleccione los empleados.
2. Elija el tamaño: 2 o 2.5 pulgadas.
3. Elija el formato: HTML o PDF. El valor por defecto es HTML.
4. Envíe la selección a `/admin/empleados/imprimir-qr-hoja`.

**Resultado.** Con formato HTML, se abre la hoja `admin/empleados/print-sheet` (`apps/web/routes/admin.js:745`). Con formato PDF, se genera el archivo (`apps/web/routes/admin.js:644`). El tamaño es 2.5 pulgadas solo si se pide 2.5 o más (`apps/web/routes/admin.js:644`).

**Casos especiales.**

- Sin coincidencias: solo se imprimen los empleados que aparecen en el listado de `/empleados`. Si ninguno coincide, la pantalla muestra un mensaje de error (`apps/web/routes/admin.js:661`).
- Dependencia de PDF ausente: la pantalla muestra un aviso para usar la impresión HTML (`apps/web/routes/admin.js:152`).
- Impresión parcial: cada empleado que falla se acumula en la lista de fallidos. El resto de los empleados se imprime (`apps/web/routes/admin.js:673`).

## Descargar el QR de un empleado

1. En el detalle del empleado, use la descarga del QR (`/admin/empleados/:id/qr-descargar`).

**Resultado esperado.** El navegador recibe el archivo PNG del QR (`apps/web/routes/admin.js:608`).

## Enviar el QR por correo

1. En `/admin/empleados`, seleccione los empleados.
2. Use la acción de envío de QR, que llama a `POST /admin/empleados/enviar-qr` (`apps/web/routes/admin.js:770`).

**Resultado.** La web reenvía la selección a `POST /empleados/enviar-qr` de la API (`apps/web/routes/admin.js:777`). La API toma la lista de destinatarios de `body.ids` y envía el QR a esos empleados (`apps/api/src/empleados/empleados.controller.ts:63`).

## Mantener los catálogos

Los catálogos son áreas, subtareas, modelos, estándares y actividades indirectas. Para las reglas de cada uno, ver [Mantenimiento de catálogos](../funcionalidades/mantenimiento-de-catalogos.md).

### Pasos generales

1. Abra la pantalla del catálogo desde el menú de administración.
2. Para dar de alta, complete el formulario y envíelo.
3. Para editar, abra el registro y envíe los cambios. La ruta es `POST /admin/catalogos/<catálogo>/:id/editar`.
4. Para dar de baja, use la acción de eliminar. La ruta es `POST /admin/catalogos/<catálogo>/:id/eliminar`.

**Resultado.** El registro aparece, cambia o sale del listado según la acción (`apps/web/routes/admin.js:800`, `apps/web/routes/admin.js:814`, `apps/web/routes/admin.js:829`).

### Particularidades por catálogo

- **Áreas.** Alta, edición y baja usan la API de áreas (`apps/api/src/catalogos/areas.controller.ts:25`, `apps/api/src/catalogos/areas.controller.ts:41`, `apps/api/src/catalogos/areas.controller.ts:47`).
- **Subtareas.** Al editar, la web reasigna el área de la subtarea (`apps/web/routes/admin.js:400`).
- **Estándares.** La carga masiva usa la ruta bulk de la API (`apps/api/src/catalogos/estandares.controller.ts:32`). La edición de piezas por hora y de vigencia usa PATCH (`apps/api/src/catalogos/estandares.controller.ts:56`).
- **Actividades indirectas.** La pantalla de administración lista todas las actividades, incluidas las inactivas (`apps/api/src/catalogos/actividades-indirectas.controller.ts:41`). El listado general devuelve solo las activas (`apps/api/src/catalogos/actividades-indirectas.controller.ts:35`).

Las inconsistencias conocidas del código se listan en [Errores conocidos](../../verdad/errores-conocidos.md).

## Consultar la auditoría

1. Abra `/admin/auditoria`.
2. Elija los filtros: rango de fechas, usuario, tabla y límite de resultados.
3. Consulte.

**Resultado.** La pantalla lista los registros que cumplen los filtros. Si no se indica límite, el sistema devuelve 100 registros (`apps/api/src/auditoria/auditoria.controller.ts:26`).

Para el detalle, ver [Consulta de auditoría](../funcionalidades/consulta-de-auditoria.md).

## Usar las pantallas de encargado y consultor

El rol ADMIN puede abrir estas pantallas:

| Pantalla | Ruta | Referencia |
|---|---|---|
| Tablero de encargado | `/encargado/dashboard` | `apps/web/routes/encargado.js:165` |
| Captura de producción | `/encargado/captura` | `apps/web/routes/encargado.js:170` |
| Asignación por escaneo | `/encargado/asignar` | `apps/web/routes/encargado.js:246` |
| Tablero de consultor | `/consultor` | `apps/web/routes/consultor.js:27` |
| Histórico | `/consultor/historico` | `apps/web/routes/consultor.js:49` |

En las pantallas de encargado, el alcance por área no aplica al rol ADMIN. El ADMIN ve todas las áreas (`apps/web/routes/encargado.js:40`).

## Pantallas de error

| Pantalla | Vista |
|---|---|
| Acceso denegado | `apps/web/views/errors/403.ejs` |
| No encontrado | `apps/web/views/errors/404.ejs` |
| Error interno | `apps/web/views/errors/500.ejs` |

## Límites y errores conocidos

Las limitaciones del sistema están en [Limitaciones](../../verdad/limitaciones.md). Las inconsistencias del código están en [Errores conocidos](../../verdad/errores-conocidos.md).
