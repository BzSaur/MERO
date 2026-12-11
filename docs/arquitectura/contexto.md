# Contexto del sistema

**En pocas palabras.** MERO es un sistema de productividad en planta que asigna empleados, identificados con código QR, a subtareas y registra la producción por hora para calcular su eficiencia frente a estándares. Este documento describe el contexto general: los tres roles de usuario, las cinco piezas que componen el sistema (aplicación web, API principal, base de datos, paquete compartido y scripts de operación) y los sistemas externos con los que se conecta, como el ERP VITA y el correo. Sirve como punto de partida para entender cómo encajan las demás partes de la arquitectura.

MERO (Medición de Eficiencia y Rendimiento Operativo) es un sistema de productividad en planta. Asigna empleados, identificados con código QR, a subtareas. Captura la producción por hora y calcula la eficiencia frente a estándares. Fuente: `README.md`. El detalle del producto está en [Qué es MERO](../producto/que-es.md).

## Usuarios

El sistema reconoce tres roles, definidos en la enumeración `Rol` de `apps/api/prisma/schema.prisma:13`.

| Rol | Pantalla principal | Qué hace | Rutas que lo piden de forma explícita |
|---|---|---|---|
| `ADMIN` | `/admin` | Administra usuarios, empleados y catálogos. Consulta el tablero y la auditoría. | 49 |
| `ENCARGADO` | `/encargado` | Asigna actividades escaneando QR. Registra capturas y rechazos. Consulta su tablero. | 12 |
| `CONSULTOR` | `/consultor` | Consulta el tablero y el histórico de métricas. No escribe en ninguna entidad. | 2 |

Además, 5 rutas tras el inicio de sesión no piden rol. Las puede usar cualquier usuario autenticado. El detalle está en [Roles](../producto/roles.md) y en [Endpoints](../referencia/endpoints.md). El rol `ADMIN` también usa las pantallas de encargado y consultor, como describe [el manual del rol ADMIN](../producto/manuales/admin.md).

## Componentes internos

El sistema tiene cinco piezas que se ejecutan en contenedores. El despliegue está en [Contenedores](contenedores.md).

- **Aplicación web.** Express y EJS, en `apps/web/app.js`. Sirve 29 vistas EJS por rol y controla el acceso con middleware de sesión. No accede a la base de datos. Reenvía las operaciones a la API con la URL definida por `API_URL` (`apps/web/routes/admin.js:6`). Ver [Aplicación web](../componentes/aplicacion-web-express-y-ejs.md).
- **API principal.** NestJS 10, en `apps/api/src/main.ts`. Expone 54 endpoints. Es el único punto que lee y escribe entidades. Ver [API principal](../componentes/api-principal-nestjs.md).
- **Base de datos.** PostgreSQL 16 con Prisma 5. El esquema declara 12 modelos y 2 enumeraciones en `apps/api/prisma/schema.prisma`. Hay 3 migraciones en `apps/api/prisma`. Ver [Modelo de datos](../componentes/modelo-de-datos-prisma.md) y [Datos](datos.md).
- **Paquete compartido.** `packages/shared/src/index.ts` agrupa tipos y enumeraciones que usan los aplicativos del monorepo.
- **Scripts de operación.** `scripts/backup_pg.sh`, `scripts/restore_pg.sh`, `scripts/deploy_smart.sh` y `scripts/sql/seed_estandares.sql`. Los comandos de operación se invocan desde `Makefile` y `package.json`.

La API no guarda sesiones. Entrega tokens JWT firmados. La aplicación web guarda su sesión en el servidor con `express-session`. Ver [Inicio y cierre de sesión](../producto/funcionalidades/inicio-y-cierre-de-sesion.md).

## Sistemas externos

El sistema se conecta con los sistemas externos de la tabla. Las variables de cada conexión están en [Configuración](../referencia/configuracion.md).

| Sistema externo | Cómo se conecta | Dónde está en el código | Para qué lo usa el sistema |
|---|---|---|---|
| Base de datos VITA (ERP) | Variables `VITA_DB_*` | `apps/api/src/empleados/vita-sync.service.ts` | Sincroniza empleados cada 5 minutos. |
| Correo SMTP | Variables `SMTP_*` | `apps/api/src/empleados/empleados.controller.ts` | Envía los códigos QR por correo. |
| Microsoft Graph para correo | Variables `GRAPH_*` y `MAIL_PROVIDER` | `apps/api/src/empleados/empleados.controller.ts` | Envía los códigos QR por correo. `MAIL_PROVIDER` elige entre `smtp`, `graph` y `auto`. El valor por defecto es `auto`. |
| Cloudflare Tunnel | Variable `CLOUDFLARE_TUNNEL_TOKEN` y un stack Compose propio | `Makefile` (variable `COMPOSE_TUNNEL`, que apunta a `infra/docker/docker-compose.tunnel.yml`) | Da acceso externo al sistema. Corre aparte del stack de la aplicación. |
| Red `erp_erp_network` | Red Docker compartida | `Makefile` (objetivo `network-init`) | Conecta el stack de MERO con VITA. |

La sincronización con VITA corre por horario. Ver [Tareas programadas](../referencia/tareas.md) y [Empleados y sincronización con VITA](../componentes/empleados-y-sincronizacion-con-vita.md).

## Puntos de entrada

| Archivo | Función |
|---|---|
| `apps/api/src/main.ts` | Arranque de la API principal. |
| `apps/web/app.js` | Arranque de la aplicación web. |
| `apps/api/src/seed.ts` | Carga inicial de áreas, subtareas, modelos y un usuario `ADMIN`. |
| `apps/api/src/seed-empleados-test.ts` | Carga de empleados de prueba. |
| `scripts/sql/seed_estandares.sql` | Carga de 429 estándares de producción. Es idempotente. |
| `scripts/backup_pg.sh` | Respaldo de PostgreSQL en gzip, con retención de 30 días. |
| `scripts/restore_pg.sh` | Restauración de un respaldo. |
| `scripts/deploy_smart.sh` | Actualización desde `origin/main`. Aplica migraciones solo si cambió Prisma. |
| `packages/shared/src/index.ts` | Punto de entrada del paquete compartido. |

Los pasos de instalación y arranque están en [Arrancar](../desarrollo/arrancar.md). El despliegue está en [Despliegue](../desarrollo/despliegue.md).

## Cifras del sistema

- 3 roles: `ADMIN`, `ENCARGADO` y `CONSULTOR`. Ver `apps/api/prisma/schema.prisma:13`.
- 54 endpoints. Ver [Endpoints](../referencia/endpoints.md).
- 12 entidades. Ver [Entidades](../referencia/entidades.md).
- 37 variables de entorno. Ver [Configuración](../referencia/configuracion.md).
- 29 vistas EJS. Ver `apps/web/app.js`.
- 3 migraciones de base de datos. Ver `apps/api/prisma`.
- 2 archivos de prueba con 8 casos: `apps/api/src/metricas/metricas.service.spec.ts` y `apps/api/src/rechazos/rechazos.service.spec.ts`. El estado de ejecución está en [Estado real](../verdad/estado-real.md).

## Código sin uso

Los puntos de entrada del sistema son `apps/api/src/main.ts`, `apps/web/app.js`, `packages/shared/src/index.ts` y los scripts de `scripts/`. Ningún punto de entrada importa los archivos de la tabla siguiente, así que no se ejecutan. Son código sin uso y no forman parte del funcionamiento del sistema descrito en esta documentación.

| Ruta | Clasificación |
|---|---|
| `apps/web/views/usuarios.js` | código sin uso: nadie lo importa |
| `packages/shared/src/constants/horarios.ts` | código sin uso: nadie lo importa |
| `packages/shared/src/constants/index.ts` | código sin uso: nadie lo importa |
| `packages/shared/src/types/asignacion.dto.ts` | código sin uso: nadie lo importa |
| `packages/shared/src/types/captura.dto.ts` | código sin uso: nadie lo importa |
| `packages/shared/src/types/empleado.dto.ts` | código sin uso: nadie lo importa |
| `packages/shared/src/types/estandar.dto.ts` | código sin uso: nadie lo importa |
| `packages/shared/src/types/index.ts` | código sin uso: nadie lo importa |
| `packages/shared/src/types/metrica.dto.ts` | código sin uso: nadie lo importa |
| `packages/shared/src/types/role.enum.ts` | código sin uso: nadie lo importa |

## Mecanismo de acceso

El acceso se hace en dos capas. La aplicación web pide inicio de sesión con email y contraseña. Después guarda la sesión en el servidor. La API emite tokens JWT, con duración de acceso y de renovación. Las rutas de la API declaran el rol que exigen, y el mecanismo se describe en [Autenticación y autorización](../componentes/autenticacion-y-autorizacion.md) y [Inicio y cierre de sesión](../producto/funcionalidades/inicio-y-cierre-de-sesion.md).

## Dónde seguir leyendo

- Producto: [Qué es MERO](../producto/que-es.md), [Roles](../producto/roles.md) y las [funcionalidades](../producto/funcionalidades/inicio-y-cierre-de-sesion.md).
- Arquitectura: [Contenedores](contenedores.md), [Datos](datos.md) y [Transversales](transversales.md).
- Referencia: [Endpoints](../referencia/endpoints.md), [Entidades](../referencia/entidades.md), [Configuración](../referencia/configuracion.md) y [Tareas programadas](../referencia/tareas.md).
- Verdad del código: [Errores conocidos](../verdad/errores-conocidos.md), [Limitaciones](../verdad/limitaciones.md) y [Estado real](../verdad/estado-real.md).
