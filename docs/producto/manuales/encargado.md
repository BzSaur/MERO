# Manual del rol ENCARGADO

**En pocas palabras.** Este manual explica al encargado, el usuario que supervisa un área del sistema, qué tareas puede realizar al iniciar sesión. Cubre la consulta del tablero de su área, la asignación de actividades a empleados mediante escaneo de código QR, la finalización de esas asignaciones y el registro de capturas de producción y rechazos. Todas las pantallas y datos quedan limitados a la área que tiene asignada.

Este manual describe las tareas que realiza el usuario con rol ENCARGADO. El rol ve el panel de encargado y sus datos se limitan al área asignada. Los roles del sistema y sus permisos están en [roles](../roles.md).

## Alcance del rol

- El ENCARGADO entra a las pantallas `encargado/dashboard`, `encargado/captura` y `encargado/asignar` (`apps/web/routes/encargado.js:165`, `apps/web/routes/encargado.js:170`, `apps/web/routes/encargado.js:246`).
- Las rutas del área de encargado piden el rol ADMIN o ENCARGADO (`apps/web/routes/encargado.js:18`).
- Cuando el rol es ENCARGADO y su usuario tiene un área asignada, la pantalla muestra y opera solo sobre esa área (`apps/web/routes/encargado.js:40`).
- No accede al panel de administrador. Todas las rutas de `/admin` piden el rol ADMIN (`apps/web/routes/admin.js:266`).
- No accede al panel de consultor. Las rutas `/consultor` piden los roles ADMIN o CONSULTOR (`apps/web/routes/consultor.js:24`).

El detalle de los roles está en [roles](../roles.md).

## Inicio y cierre de sesión

### Iniciar sesión

1. Abra la pantalla de acceso con la ruta `/login`.
2. Escriba su correo y su contraseña en el formulario.
3. Envíe el formulario. La web envía las credenciales al API de autenticación en `POST /auth/login` (`apps/web/routes/auth.js:81`).

**Resultado esperado:** Si las credenciales son válidas, la web genera un identificador de sesión nuevo antes de guardar sus datos (`apps/web/routes/auth.js:84`). Después guarda sus datos y su token de acceso en la sesión (`apps/web/routes/auth.js:85`) y lo lleva a la pantalla de su rol. Para el rol ENCARGADO, esa pantalla es `/encargado`. La redirección sale de `ROLE_HOME` (`apps/web/routes/auth.js:93`).

**Mensajes de error al entrar:**

- Si el API rechaza las credenciales, la pantalla muestra el mensaje que envía el API o el texto "Credenciales incorrectas" (`apps/web/routes/auth.js:52`).
- Si el API de autenticación no responde, la pantalla muestra "No se pudo conectar con el API de autenticación." (`apps/web/routes/auth.js:62`).
- Si ya hay una sesión abierta, la ruta `/login` lo redirige a la pantalla de su rol (`apps/web/routes/auth.js:70`).

### Cerrar sesión

1. Use la ruta de cierre de sesión `/logout` o `/auth/logout` (`apps/web/routes/auth.js:105`, `apps/web/routes/auth.js:106`).

**Resultado esperado:** La sesión se cierra, la cookie `connect.sid` se borra y la web lo redirige a `/login` (`apps/web/routes/auth.js:40`).

Detalle del mecanismo de sesión en [inicio y cierre de sesión](../funcionalidades/inicio-y-cierre-de-sesion.md).

## Tarea 1: Consultar el tablero del área

El tablero muestra indicadores por hora y las asignaciones del día para su área.

### Pasos

1. Inicie sesión como ENCARGADO.
2. Abra la pantalla `encargado/dashboard` con la ruta `/encargado/dashboard`.
3. Revise los indicadores por hora y la lista de asignaciones del día.

**Resultado esperado:** La pantalla muestra solo los datos de su área. El tablero y las listas se filtran por el área del encargado (`apps/web/routes/encargado.js:113`). Las métricas vienen de la consulta por hora y de las asignaciones activas y del día (`apps/web/routes/encargado.js:164`).

**Errores frecuentes:**

- Entre las 18:00 y las 24:00 hora de México, la fecha del tablero puede corresponder al día siguiente. La fecha se calcula en UTC, mientras que los slots usan la hora de America/Mexico_City (`apps/web/routes/encargado.js:109`).
- Si falla la carga de las capturas de una asignación, la pantalla muestra una lista vacía de capturas y no muestra aviso (`apps/web/routes/encargado.js:142`).

Más detalle en [tableros de métricas y consulta histórica](../funcionalidades/tableros-de-metricas-y-consulta-historica.md).

## Tarea 2: Asignar una actividad por escaneo QR

Asigna a un empleado una subtarea de su área o una actividad indirecta. La asignación se hace al escanear el código QR del empleado.

### Pasos

1. Abra la pantalla `encargado/asignar` con la ruta `/encargado/asignar` (`apps/web/routes/encargado.js:246`).
2. Escanee el código QR del empleado con el lector.
3. Para una actividad directa, seleccione la subtarea y envíe el escaneo. La web lo envía a `POST /encargado/asignar/scan` (`apps/web/routes/encargado.js:304`).
4. Para una actividad indirecta, envíe el escaneo a `POST /encargado/asignar/scan-indirecta` (`apps/web/routes/encargado.js:411`).

**Resultado esperado:** Se crea la asignación activa del empleado. La asignación se registra en la API con su usuario como autor. El área de la asignación es la del encargado, aunque el formulario envíe otra (`apps/web/routes/encargado.js:331`). La API toma el usuario que registra del token de sesión (`apps/api/src/asignaciones/asignaciones.controller.ts:25`).

**Reglas que se aplican:**

- La subtarea debe existir y pertenecer al área del encargado para crear la asignación (`apps/web/routes/encargado.js:331`).
- Un empleado con asignación activa aparece en la lista de asignaciones activas. Esa lista se consulta en la API con el filtro de área (`apps/api/src/asignaciones/asignaciones.controller.ts:40`).

Detalle del flujo en [asignación de actividades por escaneo QR](../funcionalidades/asignacion-de-actividades-por-escaneo-qr.md).

## Tarea 3: Finalizar una asignación

### Pasos

1. Abra la pantalla `encargado/asignar`.
2. Ubique la asignación activa del empleado.
3. Envíe la finalización. La web lo envía a `POST /encargado/asignar/:id/finalizar` (`apps/web/routes/encargado.js:439`).

**Resultado esperado:** La asignación queda inactiva y se registra su hora de fin en la hora de CDMX (`apps/api/src/asignaciones/asignaciones.controller.ts:72`).

**Errores frecuentes:**

- Un encargado solo puede finalizar asignaciones de su área. Si la asignación es de otra área, la web no la finaliza (`apps/web/routes/encargado.js:446`).

## Tarea 4: Registrar una captura de producción

La captura registra la producción de una asignación en un slot horario. Solo se capturan slots que ya pasaron o la hora actual.

### Pasos

1. Abra la pantalla `encargado/captura` con la ruta `/encargado/captura` (`apps/web/routes/encargado.js:170`).
2. Seleccione la asignación del empleado.
3. Seleccione el slot horario que se ofrece. La pantalla ofrece el último slot válido anterior a la hora actual y el de la hora actual si es válido (`apps/web/routes/encargado.js:90`).
4. Capture la cantidad y envíe el formulario. Puede enviarlo como formulario o con la ruta AJAX `POST /encargado/captura/ajax` (`apps/web/routes/encargado.js:488`).

**Resultado esperado:** La web crea la captura en la API con `POST /capturas` y reenvía los datos del formulario (`apps/web/routes/encargado.js:225`). La captura queda ligada a la asignación y al slot.

**Calendario de captura:**

- Lunes a viernes: de 08:00 a 20:00.
- Sábado: de 08:00 a 13:00.
- Domingo: no hay slots (`apps/web/routes/encargado.js:75`).

**Reglas que se aplican:**

- La pantalla ofrece solo el último slot anterior a la hora actual (`apps/web/routes/encargado.js:92`).
- Cuando la captura choca con un registro existente, la pantalla responde con el estado 409 y muestra el mensaje de error de esa rama (`apps/web/routes/encargado.js:234`). Las inconsistencias de esta rama están en [errores conocidos](../../verdad/errores-conocidos.md).

Detalle de reglas en [captura de producción y registro de rechazos](../funcionalidades/captura-de-produccion-y-registro-de-rechazos.md).

## Tarea 5: Registrar un rechazo

Un rechazo se asocia a una captura. Registra piezas rechazadas de esa captura.

### Pasos

1. Ubique la captura a la que corresponde el rechazo.
2. Indique la cantidad rechazada, en número entero distinto de cero.
3. Indique el motivo, si lo tiene. El motivo se recorta de espacios.
4. Envíe el rechazo a `POST /encargado/rechazos` o a `POST /encargado/rechazos/ajax` (`apps/web/routes/encargado.js:464`).

**Resultado esperado:** La web reenvía el rechazo a `POST /rechazos` de la API. La API toma el usuario que registra del token de sesión, no del cuerpo de la petición (`apps/api/src/rechazos/rechazos.controller.ts:26`). El rol ENCARGADO está permitido en esa ruta (`apps/api/src/rechazos/rechazos.controller.ts:23`).

**Errores frecuentes:**

- Si la captura o la cantidad no son enteros distintos de cero, la web no envía el rechazo (`apps/web/routes/encargado.js:470`).
- Si el motivo queda vacío después de recortarlo, no se envía ese campo (`apps/web/routes/encargado.js:470`).

## Mensajes de error y de éxito

Cada acción muestra un mensaje de éxito o de error en la siguiente pantalla. Los mensajes se guardan en la sesión (`apps/web/routes/encargado.js:225`).

Las inconsistencias conocidas del código están en [errores conocidos](../../verdad/errores-conocidos.md).
