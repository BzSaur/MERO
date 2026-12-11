# Componente Auditoría

**En pocas palabras.** El componente Auditoría guarda un registro de cada escritura exitosa que la API completa (crear, modificar o eliminar) y permite consultar esa bitácora. Funciona con un interceptor global que captura las respuestas y un servicio que escribe y busca en la tabla de auditoría. Solo el rol administrador puede consultar los registros, que se filtran por fechas, usuario, tabla y cantidad.

## Responsabilidad

El componente registra cada escritura de la API que termina con éxito y expone la consulta de esos registros con `GET /auditoria`. Tiene dos piezas: un interceptor global que captura las escrituras y un servicio que guarda y consulta la tabla `meroAuditoria`. El detalle de la funcionalidad para el usuario está en [Consulta de auditoría](../producto/funcionalidades/consulta-de-auditoria.md).

## Dónde vive

Todo el componente está en `apps/api/src/auditoria/`.

| Archivo | Símbolo principal | Función |
|---|---|---|
| `apps/api/src/auditoria/auditoria.module.ts` | `AuditoriaModule` | Agrupa las piezas y registra el interceptor globalmente. |
| `apps/api/src/auditoria/auditoria.controller.ts` | `AuditoriaController` | Expone `GET /auditoria`. |
| `apps/api/src/auditoria/auditoria.interceptor.ts` | `AuditoriaInterceptor` | Captura las escrituras exitosas y llama al servicio. |
| `apps/api/src/auditoria/auditoria.service.ts` | `AuditoriaService` | Escribe y consulta `meroAuditoria`. |

El módulo registra `AuditoriaInterceptor` como proveedor `APP_INTERCEPTOR` (`apps/api/src/auditoria/auditoria.module.ts:11`), por lo que aplica a todas las rutas de la API. Solo `AuditoriaService` se exporta (`apps/api/src/auditoria/auditoria.module.ts:16`). El módulo se describe en [API principal (NestJS)](api-principal-nestjs.md).

La entidad persistida es `MeroAuditoria`. Su modelo está en [Modelo de datos (Prisma)](modelo-de-datos-prisma.md) y su ficha en [Entidades](../referencia/entidades.md).

## Entradas

### Escrituras capturadas

El interceptor `AuditoriaInterceptor` registra las peticiones POST, PATCH, PUT y DELETE (`apps/api/src/auditoria/auditoria.interceptor.ts:31`). Las peticiones con otros métodos no generan registro.

Se omiten las URL que contienen los fragmentos `/auth/`, `/metricas/stream`, `/capturas` o `/asignaciones` (`apps/api/src/auditoria/auditoria.interceptor.ts:36`). La comparación es por subcadena sobre la URL completa, con su query string.

Si la petición no trae usuario en `req.user`, no se registra nada (`apps/api/src/auditoria/auditoria.interceptor.ts:48`).

La IP del registro se toma de la cabecera `x-forwarded-for`, de su primer valor. Si la cabecera no existe, se usa `remoteAddress` del socket. Si tampoco existe, se guarda `unknown` (`apps/api/src/auditoria/auditoria.interceptor.ts:42`).

El interceptor se registra como proveedor `APP_INTERCEPTOR`, así que se aplica a todas las rutas de la aplicación (`apps/api/src/auditoria/auditoria.module.ts:11`).

### Consulta `GET /auditoria`

El endpoint `GET /auditoria` usa autenticación JWT y el rol ADMIN. El controlador aplica `JwtAuthGuard` y `RolesGuard` a nivel de clase, con el rol `ADMIN` declarado con `Roles` (`apps/api/src/auditoria/auditoria.controller.ts:8`, `apps/api/src/auditoria/auditoria.controller.ts:9`).

El endpoint recibe los parámetros de consulta `desde`, `hasta`, `usuarioId`, `tabla` y `limit`, y los pasa a `AuditoriaService.findAll` (`apps/api/src/auditoria/auditoria.controller.ts:21`). Si no llega `limit`, el valor por defecto es 100 (`apps/api/src/auditoria/auditoria.controller.ts:26`).

## Salidas

### Registro persistido

Cada escritura capturada crea una fila en `meroAuditoria` con estos campos (`apps/api/src/auditoria/auditoria.service.ts:27`):

- `usuarioId`: id del usuario de `req.user`.
- `accion`: método HTTP de la petición (`apps/api/src/auditoria/auditoria.interceptor.ts:63`).
- `tabla`: nombre derivado de la URL (ver [Tabla derivada de la URL](#tabla-derivada-de-la-url)).
- `registroId`: campo `id` de la respuesta. Vale `0` si la respuesta no trae `id` o si es nulo (`apps/api/src/auditoria/auditoria.interceptor.ts:58`).
- `datosDespues`: respuesta completa de la petición (`apps/api/src/auditoria/auditoria.interceptor.ts:63`).
- `datosAntes`: el interceptor no lo llena.
- `ip`: IP calculada según la sección de entradas.

`AuditoriaService` recibe `usuarioId`, `accion`, `tabla`, `registroId` e `ip`. Los campos `datosAntes` y `datosDespues` son opcionales (`apps/api/src/auditoria/auditoria.service.ts:16`). Si llegan `null` o `undefined`, se guardan como `undefined` (`apps/api/src/auditoria/auditoria.service.ts:31`).

La escritura se hace dentro de `tap` de RxJS, cuando el manejador termina con éxito (`apps/api/src/auditoria/auditoria.interceptor.ts:47`). La respuesta de la petición original no cambia (`apps/api/src/auditoria/auditoria.interceptor.ts:69`).

### Respuesta de `GET /auditoria`

El servicio devuelve los registros de `meroAuditoria` ordenados por `timestamp` descendente (`apps/api/src/auditoria/auditoria.service.ts:52`). El servicio no transforma las filas.

## Reglas de la consulta

Estas reglas fijan cómo `AuditoriaService.findAll` interpreta los filtros:

- `desde` y `hasta` filtran `timestamp` con `gte` y `lte`. Cada límite se aplica solo si llega (`apps/api/src/auditoria/auditoria.service.ts:41`).
- Los valores de `desde` y `hasta` se convierten a `Date` sin validar el formato (`apps/api/src/auditoria/auditoria.service.ts:44`).
- `usuarioId` filtra solo si su valor es verdadero. El valor `0` no filtra (`apps/api/src/auditoria/auditoria.service.ts:49`).
- `tabla` filtra por coincidencia exacta y solo si tiene valor (`apps/api/src/auditoria/auditoria.service.ts:50`).
- `limit` fija el número de resultados (`apps/api/src/auditoria/auditoria.service.ts:53`). El controlador usa 100 cuando el parámetro no llega (`apps/api/src/auditoria/auditoria.controller.ts:26`).

## Acceso

`AuditoriaController` aplica `JwtAuthGuard` y `RolesGuard` a nivel de clase, y declara el rol `ADMIN` para todas sus rutas (`apps/api/src/auditoria/auditoria.controller.ts:8`, `apps/api/src/auditoria/auditoria.controller.ts:9`). Solo el rol `ADMIN` consulta la bitácora. El mecanismo de sesión y de roles está en [Autenticación y autorización](autenticacion-y-autorizacion.md) y en [Roles](../producto/roles.md).

El interceptor no aplica control de acceso propio. Registra todas las escrituras exitosas que llegan a la API con usuario, según la sección de entradas.

## Tabla derivada de la URL

El nombre de la tabla se forma con el prefijo fijo `mero_` y el segundo segmento de la ruta que sigue a `/api/` (`apps/api/src/auditoria/auditoria.interceptor.ts:54`). Por ejemplo, `/api/catalogos/areas` produce `mero_areas`. Si la ruta tiene un solo segmento, se usa ese segmento.

El nombre sale de la URL y no de un modelo de Prisma. Por eso el valor de `tabla` no siempre coincide con un modelo.

## Dependencias

- `PrismaService` para `create` y `findMany` sobre `meroAuditoria` (`apps/api/src/auditoria/auditoria.service.ts:2`, `apps/api/src/auditoria/auditoria.service.ts:25`, `apps/api/src/auditoria/auditoria.service.ts:39`).
- `JwtAuthGuard`, `RolesGuard` y el decorador `Roles` (`apps/api/src/auditoria/auditoria.controller.ts:2`, `apps/api/src/auditoria/auditoria.controller.ts:3`, `apps/api/src/auditoria/auditoria.controller.ts:4`).
- `AuditoriaService` dentro del interceptor (`apps/api/src/auditoria/auditoria.interceptor.ts:9`).
- `APP_INTERCEPTOR` de `@nestjs/core` para el registro global (`apps/api/src/auditoria/auditoria.module.ts:2`).
- Del lado de salida, el componente no llama a otros componentes. Las rutas de [Catálogos](catalogos.md), [Empleados y sincronización con VITA](empleados-y-sincronizacion-con-vita.md) y [Usuarios](../producto/funcionalidades/administracion-de-usuarios.md) producen registros al pasar por el interceptor. Las rutas de [Capturas y rechazos](capturas-y-rechazos.md) y de [Asignaciones](asignaciones.md) no producen registros por la exclusión de la sección de entradas.

## Límites

- Solo se registran las respuestas exitosas. Las peticiones que terminan con error no generan registro (`apps/api/src/auditoria/auditoria.interceptor.ts:47`).
- Si la escritura del registro falla, el error se descarta y la respuesta de la petición no cambia (`apps/api/src/auditoria/auditoria.interceptor.ts:69`). Las inconsistencias conocidas están en [Errores conocidos](../verdad/errores-conocidos.md).
- Una respuesta sin `id` deja `registroId` en `0`. Ese valor es el mismo que el de un id real `0` (`apps/api/src/auditoria/auditoria.interceptor.ts:58`).
- Un `usuarioId` igual a `0` no se aplica como filtro, porque el filtro se activa solo con un valor verdadero (`apps/api/src/auditoria/auditoria.service.ts:49`).

Las limitaciones generales del sistema están en [Limitaciones](../verdad/limitaciones.md).

## Relación con otros documentos

- Endpoint y parámetros: [Endpoints](../referencia/endpoints.md).
- Flujo de una escritura con auditoría: [Flujos](../desarrollo/flujos.md).
- Estructura transversal: [Transversales](../arquitectura/transversales.md).
