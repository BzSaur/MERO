# Flujos de cambio

**En pocas palabras.** Este documento explica dónde tocar el código para agregar o cambiar una funcionalidad, una ruta de la interfaz de programación, una entidad de datos o una tarea programada. Recorre las capas del sistema, desde la interfaz web y la API hasta el esquema de la base de datos, y señala qué parte de cada una corresponde a cada tipo de cambio. También indica cómo llevar el cambio a producción y dónde están los contratos detallados de cada componente.

Esta guía indica dónde se toca el código para agregar o cambiar una funcionalidad, un endpoint o una entidad. Describe las capas del sistema y los archivos que cada tipo de cambio toca. Los contratos de cada parte están en sus componentes, y las listas completas están en referencia.

## Capas que intervienen

| Capa | Dónde está | Qué contiene |
|---|---|---|
| Arranque de la API | `apps/api/src/app.module.ts` | Módulos que la API carga. |
| Controladores | `apps/api/src/<módulo>/<módulo>.controller.ts`, por ejemplo `apps/api/src/asignaciones/asignaciones.controller.ts` | Rutas HTTP de cada módulo. |
| Servicios | `apps/api/src/<módulo>/<módulo>.service.ts`, por ejemplo `apps/api/src/asignaciones/asignaciones.service.ts` | Lógica de cada módulo. |
| Módulo de Nest | `apps/api/src/<módulo>/<módulo>.module.ts`, por ejemplo `apps/api/src/asignaciones/asignaciones.module.ts` | Agrupa controlador, servicio y DTO. |
| Autenticación | `apps/api/src/auth/guards/jwt-auth.guard.ts`, `apps/api/src/auth/guards/roles.guard.ts`, `apps/api/src/auth/decorators/roles.decorator.ts` | Guards de sesión y de rol, y el decorador que declara el rol de cada ruta. |
| Auditoría | `apps/api/src/auditoria/auditoria.interceptor.ts` | Interceptor que registra operaciones. Su alcance está en [auditoría](../componentes/auditoria.md). |
| Esquema de datos | `apps/api/prisma/schema.prisma` | Modelos y enumeraciones. El enum `Rol` está en `apps/api/prisma/schema.prisma:13`. |
| Migraciones | `apps/api/prisma/migrations/` | Una carpeta SQL por migración. |
| Rutas web | `apps/web/routes/auth.js`, `apps/web/routes/admin.js`, `apps/web/routes/encargado.js`, `apps/web/routes/consultor.js` | Pantallas por rol. Llaman a la API. |
| Middleware web | `apps/web/middleware/auth.js` | Control de sesión de las pantallas. |
| Vistas | `apps/web/views/<rol>/dashboard.ejs` | Plantillas EJS por rol. |
| Scripts de cliente | `apps/web/public/js/` | Código que corre en el navegador. |
| Tipos compartidos | `packages/shared/src/index.ts` | Punto de entrada de tipos compartidos. |

La web no accede a la base de datos. Toda lectura y escritura pasa por la API. Ver [aplicación web](../componentes/aplicacion-web-express-y-ejs.md).

## Agregar una funcionalidad

1. Elegir los roles que la usan. Los roles son ADMIN, ENCARGADO y CONSULTOR, según [roles](../producto/roles.md) y el enum `Rol` en `apps/api/prisma/schema.prisma:13`.
2. Crear la carpeta del módulo en `apps/api/src/` con controlador, servicio, módulo y DTO. El patrón está en `apps/api/src/asignaciones/`.
3. Registrar el módulo en `apps/api/src/app.module.ts`.
4. Declarar el rol de cada ruta con el decorador de `apps/api/src/auth/decorators/roles.decorator.ts`. El guard `apps/api/src/auth/guards/roles.guard.ts` aplica esa declaración. El guard `apps/api/src/auth/guards/jwt-auth.guard.ts` exige sesión. El mecanismo completo está en [autenticación y autorización](../componentes/autenticacion-y-autorizacion.md).
5. Si la funcionalidad tiene pantalla, agregar la ruta en `apps/web/routes/<rol>.js` y la vista en `apps/web/views/<rol>/`. Si necesita código en el navegador, va en `apps/web/public/js/`.
6. Documentar la funcionalidad en `producto/funcionalidades/`, el uso por rol en `producto/manuales/` y las rutas en [endpoints](../referencia/endpoints.md).

## Agregar o cambiar un endpoint

1. Agregar o modificar el método en el controlador del módulo, por ejemplo `apps/api/src/catalogos/areas.controller.ts`.
2. Declarar el rol con el decorador de `apps/api/src/auth/decorators/roles.decorator.ts`. Una ruta sin rol declarado queda con el alcance que le da el montaje del módulo. Ver [endpoints](../referencia/endpoints.md).
3. Si la pantalla web llama al endpoint, actualizar la ruta del rol correspondiente en `apps/web/routes/`.
4. Actualizar la fila del endpoint en [endpoints](../referencia/endpoints.md). El inventario tiene 54 endpoints.
5. Si el endpoint escribe datos, revisar su registro en auditoría con `apps/api/src/auditoria/auditoria.interceptor.ts`. Ver [auditoría](../componentes/auditoria.md).

## Agregar o cambiar una entidad

1. Editar el modelo de datos en `apps/api/prisma/schema.prisma`. El esquema define 12 entidades. Ver [entidades](../referencia/entidades.md).
2. Crear la migración de base de datos. Las migraciones del sistema están en `apps/api/prisma/migrations/`; suman 3.
3. Regenerar el cliente de Prisma después de cambiar el esquema.
4. Si la entidad necesita datos iniciales, editar `apps/api/src/seed.ts`. El archivo `apps/api/src/seed-empleados-test.ts` carga empleados de prueba. Los estándares se cargan desde `scripts/sql/seed_estandares.sql`.
5. Si un campo de estado lo escriben varios archivos, cada escritura aplica su propia lógica. La inconsistencia está registrada en [INC-001](../verdad/errores-conocidos.md), con evidencia en `apps/api/src/seed.ts:250`.
6. Documentar la entidad en [entidades](../referencia/entidades.md), en [datos](../arquitectura/datos.md) y en [modelo de datos](../componentes/modelo-de-datos-prisma.md).
7. Si la entidad tiene tipos compartidos, agregarlos en `packages/shared/src/index.ts`. Los archivos de `packages/shared/src/types/` son código sin uso: ningún punto de entrada los importa.

## Cambiar una tarea programada

El sistema tiene 0 tareas programadas. La lista de tareas y su estado están en [tareas](../referencia/tareas.md).

La lógica de limpieza está en `apps/api/src/limpieza/limpieza.service.ts`. La lógica de sincronización con VITA está en `apps/api/src/empleados/vita-sync.service.ts`. Su comportamiento se describe en [limpieza programada](../componentes/limpieza-programada.md) y en [empleados y sincronización con VITA](../componentes/empleados-y-sincronizacion-con-vita.md).

Para cambiar esa lógica, editar el servicio correspondiente y revisar el componente enlazado.

## Cambiar una variable de entorno

Las variables se documentan en [configuración](../referencia/configuracion.md), con su lugar de lectura y su valor por defecto. Los valores reales viven en el entorno de cada instalación.

## Pruebas

- `apps/api/jest.config.js` configura Jest para la API.
- `apps/api/src/metricas/metricas.service.spec.ts` y `apps/api/src/rechazos/rechazos.service.spec.ts` contienen 8 casos en total.

El estado de ejecución de las pruebas está en [estado real](../verdad/estado-real.md).

## Llevar un cambio a producción

El comando `make deploy` ejecuta `scripts/deploy_smart.sh`. El script trae `origin/main`, aplica las migraciones de Prisma si cambió el esquema y reconstruye los servicios tocados. Los comandos `make rebuild-api` y `make rebuild-web` reconstruyen un solo servicio. El flujo completo está en [despliegue](despliegue.md). El arranque local está en [arrancar](arrancar.md).

## Seguridad

Las rutas nuevas heredan el mecanismo de sesión y de rol descrito en [autenticación y autorización](../componentes/autenticacion-y-autorizacion.md). Los secretos de JWT y de base de datos se leen del entorno, según [configuración](../referencia/configuracion.md).
