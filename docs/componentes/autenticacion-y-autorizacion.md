# Autenticación y autorización

**En pocas palabras.** Este componente de la API identifica a los usuarios y controla qué puede hacer cada uno. Emite credenciales al iniciar sesión, las renueva cuando hace falta y verifica la credencial que acompaña a cada petición. Además, restringe el acceso a cada ruta protegida según el rol del usuario.

## Responsabilidad

Este componente emite y renueva tokens JWT, valida el token de cada petición a la API y aplica las guardas de acceso por rol. Los archivos del módulo están en `apps/api/src/auth/`. El módulo no escribe en la base de datos. Solo lee la tabla de usuarios para autenticar en el inicio de sesión y en la renovación (`apps/api/src/auth/auth.service.ts:AuthService.login`, `apps/api/src/auth/auth.service.ts:AuthService.refresh`).

El flujo de usuario de inicio y cierre de sesión se describe en [inicio-y-cierre-de-sesion](../producto/funcionalidades/inicio-y-cierre-de-sesion.md). Los roles se describen en [roles](../producto/roles.md).

## Dónde vive

| Archivo | Función en el componente |
|---|---|
| `apps/api/src/auth/auth.module.ts` | Registra Passport, JwtModule y los proveedores del módulo. |
| `apps/api/src/auth/auth.controller.ts` | Expone los dos endpoints del módulo bajo `/auth`. |
| `apps/api/src/auth/auth.service.ts` | Autentica usuarios, valida refrescos y firma tokens. |
| `apps/api/src/auth/jwt.strategy.ts` | Estrategia `jwt` de Passport que valida el token Bearer. |
| `apps/api/src/auth/guards/jwt-auth.guard.ts` | Guarda `JwtAuthGuard`, basada en la estrategia `jwt`. |
| `apps/api/src/auth/guards/roles.guard.ts` | Guarda `RolesGuard`, que compara el rol con los roles requeridos. |
| `apps/api/src/auth/decorators/roles.decorator.ts` | Decorador `Roles`, que guarda los roles requeridos como metadatos. |
| `apps/api/src/auth/dto/login.dto.ts` | DTO de entrada del inicio de sesión. |

El módulo se integra en la API principal, descrita en [api-principal-nestjs](api-principal-nestjs.md).

## Entradas y salidas

| Entrada | Forma | Cita |
|---|---|---|
| `POST /auth/login` | Cuerpo tipado como `LoginDto`, con `email` y `password`. | `apps/api/src/auth/auth.controller.ts:9`, `apps/api/src/auth/dto/login.dto.ts` |
| `POST /auth/refresh` | Cuerpo con el campo `refreshToken`. | `apps/api/src/auth/auth.controller.ts:15`, `apps/api/src/auth/auth.controller.ts:17` |
| Cabecera `Authorization` con esquema `Bearer` | Token de acceso en cada petición protegida. | `apps/api/src/auth/jwt.strategy.ts:JwtStrategy.constructor` |

| Salida | Contenido | Cita |
|---|---|---|
| Respuesta de login | Objeto de usuario (id, nombre, email, rol, areaId) y par de tokens. | `apps/api/src/auth/auth.service.ts:33`, `apps/api/src/auth/auth.service.ts:36` |
| Respuesta de refresh | Par de tokens nuevo. | `apps/api/src/auth/auth.service.ts:46` |
| Usuario de la petición | Objeto `{ id, email, rol }` tomado de los claims del token. | `apps/api/src/auth/jwt.strategy.ts:JwtStrategy.validate` |
| Errores de autenticación | Respuesta 401 con mensaje fijo por caso. | `apps/api/src/auth/auth.service.ts:20`, `apps/api/src/auth/auth.service.ts:28`, `apps/api/src/auth/auth.service.ts:42` |

Ambos endpoints POST responden con código 200. El decorador `@HttpCode(HttpStatus.OK)` fija ese código (`apps/api/src/auth/auth.controller.ts:10`).

## Flujo de tokens

**Inicio de sesión.** `AuthService.login` busca en la tabla `meroUsuario` el usuario cuyo email coincide con el enviado (`apps/api/src/auth/auth.service.ts:20`). Compara la contraseña con bcrypt contra `passwordHash` (`apps/api/src/auth/auth.service.ts:28`). Si el usuario no existe o la contraseña no coincide, responde 401 con el mensaje `Credenciales inválidas`. Si la autenticación es correcta, emite el par de tokens con id, email y rol del usuario, y responde con el objeto de usuario (`apps/api/src/auth/auth.service.ts:33`, `apps/api/src/auth/auth.service.ts:36`).

**Renovación.** `AuthService.refresh` verifica el `refreshToken` con la clave `JWT_REFRESH_SECRET` (`apps/api/src/auth/auth.service.ts:42`). Después busca el usuario por el claim `sub` del token. Si el usuario existe, emite un par nuevo (`apps/api/src/auth/auth.service.ts:46`). Los fallos del bloque de renovación responden 401 con el mensaje `Token de refresco inválido` (`apps/api/src/auth/auth.service.ts:55`).

**Emisión.** `AuthService.generateTokens` firma el token de acceso con el payload `{ sub, email, rol }` y la configuración del `JwtService` registrada en el módulo (`apps/api/src/auth/auth.service.ts:63`). Firma el token de refresco con `JWT_REFRESH_SECRET` y con la duración `JWT_REFRESH_EXPIRES_IN`, que por defecto es `7d` (`apps/api/src/auth/auth.service.ts:67`).

**Validación por petición.** `JwtStrategy` toma el token Bearer de la cabecera `Authorization`, verifica su firma con `JWT_SECRET` y rechaza los tokens vencidos (`apps/api/src/auth/jwt.strategy.ts:JwtStrategy.constructor`). Después construye el usuario de la petición a partir de los claims: `{ id: sub, email, rol }` (`apps/api/src/auth/jwt.strategy.ts:JwtStrategy.validate`).

## Roles y guardas

Los roles del sistema son `ADMIN`, `ENCARGADO` y `CONSULTOR` (ver [roles](../producto/roles.md)). El decorador `Roles` recibe los nombres de rol como cadenas y los guarda bajo la clave `ROLES_KEY`, cuyo valor es `roles` (`apps/api/src/auth/decorators/roles.decorator.ts:3`, `apps/api/src/auth/decorators/roles.decorator.ts:4`).

`RolesGuard` lee los roles requeridos con `Reflector.getAllAndOverride` (`apps/api/src/auth/guards/roles.guard.ts:10`). Los roles declarados en el manejador tienen prioridad sobre los de la clase. Si no hay roles requeridos, el guard permite la petición (`apps/api/src/auth/guards/roles.guard.ts:15`). Si hay roles requeridos, concede el acceso cuando `user.rol` está en la lista. El usuario se toma de la petición HTTP (`apps/api/src/auth/guards/roles.guard.ts:19`, `apps/api/src/auth/guards/roles.guard.ts:20`).

`JwtAuthGuard` hereda de `AuthGuard('jwt')` y delega la autenticación en la estrategia `jwt` (`apps/api/src/auth/guards/jwt-auth.guard.ts:5`).

Qué ruta usa cada guarda se lista en [endpoints](../referencia/endpoints.md).

## Dependencias

- Base de datos: `PrismaService` y el modelo `meroUsuario`, para el inicio de sesión y la renovación (`apps/api/src/auth/auth.service.ts`). Ver [modelo-de-datos-prisma](modelo-de-datos-prisma.md).
- Librerías: `bcrypt` para comparar contraseñas, `@nestjs/jwt` para firmar y verificar, `@nestjs/passport` y `passport-jwt` para la estrategia, `@nestjs/config` para leer la configuración, `class-validator` para el DTO de login y `@nestjs/core` para `Reflector`.
- Configuración: `JWT_SECRET`, `JWT_EXPIRES_IN` (por defecto `8h`), `JWT_REFRESH_SECRET` y `JWT_REFRESH_EXPIRES_IN` (por defecto `7d`) (`apps/api/src/auth/auth.module.ts:16`, `apps/api/src/auth/auth.module.ts:17`, `apps/api/src/auth/auth.service.ts:67`). Las variables completas están en [configuracion](../referencia/configuracion.md).

El módulo de autenticación registra la estrategia `jwt` por defecto (`apps/api/src/auth/auth.module.ts:11`) y configura `JwtModule` de forma asíncrona (`apps/api/src/auth/auth.module.ts:12`). Exporta `AuthService`; `JwtStrategy` queda dentro del módulo (`apps/api/src/auth/auth.module.ts:23`).

## Límites del componente

- El componente expone dos endpoints: `/auth/login` y `/auth/refresh` (`apps/api/src/auth/auth.controller.ts:9`, `apps/api/src/auth/auth.controller.ts:15`). No hay endpoint de cierre de sesión en este componente.
- La validación de un token de acceso comprueba la firma y la expiración. `JwtStrategy.validate` toma el rol y el email del usuario de la petición de los claims del token (`apps/api/src/auth/jwt.strategy.ts:JwtStrategy.validate`).
- La vigencia de cada token la determina su expiración, definida al emitirlo (`apps/api/src/auth/auth.service.ts:63`, `apps/api/src/auth/auth.service.ts:67`).
- La validación del DTO de login la aplica el pipe de validación global de la aplicación. El DTO exige formato de email y que la contraseña sea texto no vacío (`apps/api/src/auth/dto/login.dto.ts:4`, `apps/api/src/auth/dto/login.dto.ts:7`, `apps/api/src/auth/dto/login.dto.ts:8`).
- El refresco de token no usa DTO. Toma el campo `refreshToken` del cuerpo (`apps/api/src/auth/auth.controller.ts:17`).
- La creación y gestión de usuarios no pertenece a este componente. Se describe en [administracion-de-usuarios](../producto/funcionalidades/administracion-de-usuarios.md).

Las inconsistencias y limitaciones registradas del sistema están en [errores-conocidos](../verdad/errores-conocidos.md) y [limitaciones](../verdad/limitaciones.md).

## Relacionados

- [API principal (NestJS)](api-principal-nestjs.md)
- [Inicio y cierre de sesión](../producto/funcionalidades/inicio-y-cierre-de-sesion.md)
- [Roles](../producto/roles.md)
- [Configuración](../referencia/configuracion.md)
- [Endpoints](../referencia/endpoints.md)
- [Transversales](../arquitectura/transversales.md)
