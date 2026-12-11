# Qué es MERO

**En pocas palabras.** MERO es un sistema de productividad para planta que registra quién trabaja en cada actividad, cuánta producción se obtiene por hora y qué eficiencia tiene cada área frente a su estándar. Encargados, administradores y consultores lo usan desde paneles separados por rol, cada uno con su propio alcance. Los datos de empleados llegan desde el ERP externo de la empresa, y la información de producción sale de lo que se captura en la planta.

MERO (Medición de Eficiencia y Rendimiento Operativo) es un sistema de productividad para planta. Asigna empleados a subtareas escaneando su código QR, registra la producción por hora y calcula la eficiencia frente a estándares (`README.md:1`, `README.md:3`).

Este documento describe el problema, los usuarios, el alcance y los límites del sistema. Los términos usados aparecen en el [glosario](#glosario).

## Problema

MERO registra quién trabaja en cada subtarea, cuánta producción se obtiene por hora y qué eficiencia tiene cada área frente a su estándar (`README.md:3`). Con esos datos, el encargado de un área asigna actividades y captura la producción, y el administrador y el consultor leen los indicadores en tableros (`funcionalidades/asignacion-de-actividades-por-escaneo-qr.md`, `funcionalidades/captura-de-produccion-y-registro-de-rechazos.md`, `funcionalidades/tableros-de-metricas-y-consulta-historica.md`).

## Usuarios

El sistema tiene tres roles. Cada rol entra a su propio panel y solo puede usar las rutas que su rol permite (`apps/api/prisma/schema.prisma:13`, [roles](roles.md)).

| Rol | Panel | Qué hace | Rutas que exigen el rol |
|---|---|---|---|
| `ADMIN` | `/admin` | Administra usuarios, empleados y catálogos; consulta el tablero y la auditoría. | 49 |
| `ENCARGADO` | `/encargado` | Asigna actividades por escaneo QR, registra capturas y rechazos, y consulta su tablero. | 12 |
| `CONSULTOR` | `/consultor` | Consulta el tablero y el histórico de métricas. No escribe en ninguna entidad (`apps/web/routes/consultor.js:consultor`). | 2 |

Otras 5 rutas solo piden un usuario autenticado, sin rol concreto ([endpoints](../referencia/endpoints.md)). Cada rol tiene su manual: [admin](manuales/admin.md), [encargado](manuales/encargado.md) y [consultor](manuales/consultor.md).

## Alcance

MERO cubre ocho funcionalidades:

| Funcionalidad | Qué permite |
|---|---|
| [Inicio y cierre de sesión](funcionalidades/inicio-y-cierre-de-sesion.md) | Entrar y salir de la web con email y contraseña, y obtener o renovar tokens de la API. |
| [Administración de usuarios](funcionalidades/administracion-de-usuarios.md) | Dar de alta, consultar, editar y eliminar usuarios. |
| [Gestión de empleados y códigos QR](funcionalidades/gestion-de-empleados-y-codigos-qr.md) | Consultar empleados, imprimir o enviar sus códigos QR y sincronizarlos desde VITA. |
| [Mantenimiento de catálogos](funcionalidades/mantenimiento-de-catalogos.md) | Gestionar áreas, subtareas, modelos, estándares y actividades indirectas. |
| [Asignación de actividades por escaneo QR](funcionalidades/asignacion-de-actividades-por-escaneo-qr.md) | Asignar y finalizar actividades directas e indirectas. |
| [Captura de producción y registro de rechazos](funcionalidades/captura-de-produccion-y-registro-de-rechazos.md) | Registrar capturas ligadas a una asignación y los rechazos asociados. |
| [Tableros de métricas y consulta histórica](funcionalidades/tableros-de-metricas-y-consulta-historica.md) | Mostrar indicadores por hora, por día e históricos. |
| [Consulta de auditoría](funcionalidades/consulta-de-auditoria.md) | Consultar el registro de auditoría que alimenta un interceptor de la API. |

Piezas técnicas: una API REST en NestJS, una web en Express con EJS, PostgreSQL 16 y Prisma 5 (`README.md`, tabla Stack). El [contexto de arquitectura](../arquitectura/contexto.md) y los [contenedores](../arquitectura/contenedores.md) describen cómo se conectan.

Tamaño del sistema: 54 endpoints ([endpoints](../referencia/endpoints.md)), 12 entidades ([entidades](../referencia/entidades.md)) y 37 variables de entorno ([configuración](../referencia/configuracion.md)).

Integraciones externas:

- **VITA**: base de datos del ERP externo. Los empleados se sincronizan desde ella cada 5 minutos (`apps/api/src/empleados/vita-sync.service.ts`).
- **Correo**: el envío de códigos QR usa SMTP o Microsoft Graph, según `MAIL_PROVIDER` (`apps/api/src/empleados/empleados.controller.ts`).
- **Cloudflare Tunnel**: acceso externo, configurado por variables de entorno (`README.md`, sección Cloudflare Tunnel).

## Qué no hace

- **No guarda sesiones en la API.** La web guarda la sesión en el servidor y la API entrega tokens firmados ([inicio y cierre de sesión](funcionalidades/inicio-y-cierre-de-sesion.md)).
- **La web no accede a la base de datos.** Toda lectura y escritura de entidades pasa por la API ([aplicación web](../componentes/aplicacion-web-express-y-ejs.md)).
- **El consultor no escribe datos.** Sus pantallas leen métricas y catálogos ([manual del consultor](manuales/consultor.md)).
- **No es la fuente de datos de empleados.** Los empleados se leen de VITA por sincronización ([gestión de empleados](funcionalidades/gestion-de-empleados-y-codigos-qr.md)).
- **No calcula la producción fuera de sus capturas.** Las métricas salen de las capturas y de los estándares cargados en los catálogos ([tableros](funcionalidades/tableros-de-metricas-y-consulta-historica.md)).

Los límites que impone el código están en [limitaciones](../verdad/limitaciones.md). Las inconsistencias están en [errores conocidos](../verdad/errores-conocidos.md). Lo que solo se puede comprobar ejecutando el sistema está en [estado real](../verdad/estado-real.md).

## Glosario

| Término | Significado | Dónde se describe |
|---|---|---|
| Área | Agrupación de subtareas que un encargado gestiona. | [catálogos](funcionalidades/mantenimiento-de-catalogos.md) |
| Subtarea | Paso de producción dentro de un área. El catálogo de estándares cubre 33 subtareas. | `README.md`, sección Seeds |
| Modelo | Producto sobre el que se mide la producción. El catálogo de estándares cubre 13 modelos. | `scripts/sql/seed_estandares.sql` |
| Estándar | Producción esperada por subtarea y modelo. Es la base de la eficiencia. | [catálogos](funcionalidades/mantenimiento-de-catalogos.md) |
| Actividad directa | Actividad de producción asignada a un empleado. | [asignación por QR](funcionalidades/asignacion-de-actividades-por-escaneo-qr.md) |
| Actividad indirecta | Actividad de apoyo que se asigna igual que una directa, desde el catálogo de actividades indirectas. | [asignación por QR](funcionalidades/asignacion-de-actividades-por-escaneo-qr.md) |
| Código QR | Código de cada empleado. El encargado lo escanea para asignarle actividades. | [gestión de empleados](funcionalidades/gestion-de-empleados-y-codigos-qr.md) |
| Asignación | Vínculo entre un empleado y una actividad, que el encargado puede finalizar. | [asignación por QR](funcionalidades/asignacion-de-actividades-por-escaneo-qr.md) |
| Captura | Registro de producción ligado a una asignación. | [captura y rechazos](funcionalidades/captura-de-produccion-y-registro-de-rechazos.md) |
| Rechazo | Registro asociado a una captura o a una asignación. | [captura y rechazos](funcionalidades/captura-de-produccion-y-registro-de-rechazos.md) |
| Eficiencia | Relación entre la producción registrada y el estándar de la subtarea y el modelo. | `README.md:3` |
| Tablero | Pantalla de indicadores por hora, por día e históricos. | [tableros](funcionalidades/tableros-de-metricas-y-consulta-historica.md) |
| Auditoría | Registro de operaciones de la API, alimentado por un interceptor. | [consulta de auditoría](funcionalidades/consulta-de-auditoria.md) |
| VITA | ERP externo del que se leen los empleados. Usa la red `erp_erp_network`. | `README.md`, tabla Stack |
| Token JWT | Token firmado que la API entrega para autenticar peticiones. | [inicio y cierre de sesión](funcionalidades/inicio-y-cierre-de-sesion.md) |
| Sesión web | Sesión que la web guarda en el servidor con express-session. | [inicio y cierre de sesión](funcionalidades/inicio-y-cierre-de-sesion.md) |
