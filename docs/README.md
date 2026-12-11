# MERO: documentación técnica

**En pocas palabras.** El mapa de esta documentación: qué leer según lo que necesitas, de lo general (qué es el sistema y quién lo usa) a lo técnico (componentes, contratos y cómo trabajar en el código).

Folio NG-DOC-TEC-SIN-PROYECTO. Autoría: Desarrollo Next GenIA. Estatus de la semana en [estado.md](estado.md).

| Parte | Lector | Lee | Si trabajas en |
|---|---|---|---|
| Producto y uso | cualquiera | [producto/que-es.md](producto/que-es.md) | `README.md`, `package.json`, `Makefile`, `apps/api/prisma/schema.prisma`, `apps/web/routes/consultor.js`, `apps/api/src/empleados/vita-sync.service.ts`, `apps/api/src/empleados/empleados.controller.ts`, `scripts/sql/seed_estandares.sql`, `docs/producto/**/*.md`, `docs/referencia/**/*.md` |
| Producto y uso | usuario avanzado | [producto/roles.md](producto/roles.md) | — |
| Producto y uso | usuario avanzado | [producto/funcionalidades/mantenimiento-de-catalogos.md](producto/funcionalidades/mantenimiento-de-catalogos.md) | `apps/web/routes/admin.js`, `apps/web/views/admin/catalogos/*.ejs`, `apps/api/src/catalogos/areas.controller.ts`, `apps/api/src/catalogos/subtareas.controller.ts`, `apps/api/src/catalogos/modelos.controller.ts`, `apps/api/src/catalogos/estandares.controller.ts`, `apps/api/src/catalogos/actividades-indirectas.controller.ts`, `apps/api/src/auth/guards/jwt-auth.guard.ts`, `apps/api/src/auth/guards/roles.guard.ts`, `apps/api/src/auth/decorators/roles.decorator.ts` |
| Producto y uso | usuario avanzado | [producto/funcionalidades/gestion-de-empleados-y-codigos-qr.md](producto/funcionalidades/gestion-de-empleados-y-codigos-qr.md) | `apps/web/routes/admin.js`, `apps/web/views/admin/empleados/*.ejs`, `apps/web/public/js/empleados.js`, `apps/api/src/empleados/**`, `apps/api/src/auth/guards/jwt-auth.guard.ts`, `apps/api/src/seed-empleados-test.ts` |
| Producto y uso | usuario avanzado | [producto/funcionalidades/administracion-de-usuarios.md](producto/funcionalidades/administracion-de-usuarios.md) | `apps/api/src/usuarios/**`, `apps/web/routes/admin.js`, `apps/web/views/admin/usuarios/**`, `apps/web/public/js/usuarios.js`, `apps/web/public/js/usuarios-form-alerts.js` |
| Producto y uso | usuario avanzado | [producto/funcionalidades/tableros-de-metricas-y-consulta-historica.md](producto/funcionalidades/tableros-de-metricas-y-consulta-historica.md) | `apps/web/routes/consultor.js`, `apps/web/views/consultor/dashboard.ejs`, `apps/web/views/consultor/historico.ejs`, `apps/web/views/admin/dashboard.ejs`, `apps/web/views/encargado/dashboard.ejs`, `apps/web/middleware/auth.js`, `apps/api/src/metricas/*.ts`, `apps/api/src/auth/guards/jwt-auth.guard.ts` |
| Producto y uso | usuario avanzado | [producto/funcionalidades/inicio-y-cierre-de-sesion.md](producto/funcionalidades/inicio-y-cierre-de-sesion.md) | `apps/web/routes/auth.js`, `apps/web/middleware/auth.js`, `apps/web/views/auth/login.ejs`, `apps/api/src/auth/auth.controller.ts`, `apps/api/src/auth/auth.service.ts`, `apps/api/src/auth/dto/login.dto.ts` |
| Producto y uso | usuario avanzado | [producto/funcionalidades/asignacion-de-actividades-por-escaneo-qr.md](producto/funcionalidades/asignacion-de-actividades-por-escaneo-qr.md) | `apps/api/src/asignaciones/**`, `apps/web/routes/encargado.js`, `apps/web/views/encargado/asignar.ejs`, `apps/api/src/limpieza/limpieza.service.ts` |
| Producto y uso | usuario avanzado | [producto/funcionalidades/captura-de-produccion-y-registro-de-rechazos.md](producto/funcionalidades/captura-de-produccion-y-registro-de-rechazos.md) | `apps/web/routes/encargado.js`, `apps/web/views/encargado/captura.ejs`, `apps/api/src/capturas/**`, `apps/api/src/rechazos/**` |
| Producto y uso | usuario avanzado | [producto/funcionalidades/consulta-de-auditoria.md](producto/funcionalidades/consulta-de-auditoria.md) | `apps/api/src/auditoria/**`, `apps/web/views/admin/auditoria.ejs` |
| Producto y uso | usuario final | [producto/manuales/admin.md](producto/manuales/admin.md) | `apps/web/routes/admin.js`, `apps/web/routes/auth.js`, `apps/web/routes/encargado.js`, `apps/web/routes/consultor.js`, `apps/web/views/admin/**`, `apps/web/views/auth/login.ejs`, `apps/web/views/errors/**`, `apps/api/src/usuarios/usuarios.controller.ts`, `apps/api/src/empleados/empleados.controller.ts`, `apps/api/src/catalogos/areas.controller.ts`, `apps/api/src/catalogos/estandares.controller.ts`, `apps/api/src/catalogos/actividades-indirectas.controller.ts`, `apps/api/src/auditoria/auditoria.controller.ts` |
| Producto y uso | usuario final | [producto/manuales/encargado.md](producto/manuales/encargado.md) | `apps/web/routes/encargado.js`, `apps/web/routes/auth.js`, `apps/web/routes/admin.js`, `apps/web/routes/consultor.js`, `apps/web/views/encargado/dashboard.ejs`, `apps/web/views/encargado/captura.ejs`, `apps/web/views/encargado/asignar.ejs`, `apps/web/views/auth/login.ejs`, `apps/api/src/asignaciones/asignaciones.controller.ts`, `apps/api/src/rechazos/rechazos.controller.ts` |
| Producto y uso | usuario final | [producto/manuales/consultor.md](producto/manuales/consultor.md) | `apps/web/routes/consultor.js`, `apps/web/routes/auth.js`, `apps/web/routes/admin.js`, `apps/web/routes/encargado.js`, `apps/web/views/consultor/*.ejs`, `apps/web/views/auth/login.ejs`, `apps/api/src/metricas/metricas.controller.ts` |
| Arquitectura | ingeniero | [arquitectura/contexto.md](arquitectura/contexto.md) | `README.md`, `Makefile`, `package.json`, `apps/api/src/**`, `apps/api/prisma/**`, `apps/web/**`, `packages/shared/src/**`, `scripts/**`, `infra/docker/**` |
| Arquitectura | ingeniero | [arquitectura/contenedores.md](arquitectura/contenedores.md) | `infra/docker/**`, `Makefile`, `package.json`, `README.md`, `scripts/**`, `apps/api/src/empleados/vita-sync.service.ts`, `apps/api/src/empleados/empleados.controller.ts`, `apps/api/src/limpieza/limpieza.service.ts`, `apps/web/app.js` |
| Arquitectura | ingeniero | [arquitectura/datos.md](arquitectura/datos.md) | `apps/api/prisma/schema.prisma`, `apps/api/prisma/migrations/20260219170809_init/migration.sql`, `apps/api/prisma/migrations/20260421000000_sprint_abril_2026/migration.sql` |
| Arquitectura | ingeniero | [arquitectura/transversales.md](arquitectura/transversales.md) | `apps/api/src/auth/**`, `apps/web/routes/auth.js`, `apps/web/middleware/auth.js`, `apps/api/src/app.module.ts`, `apps/web/app.js`, `.env.example` |
| Componentes | ingeniero | [componentes/api-principal-nestjs.md](componentes/api-principal-nestjs.md) | `apps/api/src/app.module.ts`, `apps/api/src/main.ts`, `apps/api/jest.config.js`, `apps/api/src/metricas/metricas.service.spec.ts`, `apps/api/src/rechazos/rechazos.service.spec.ts` |
| Componentes | ingeniero | [componentes/autenticacion-y-autorizacion.md](componentes/autenticacion-y-autorizacion.md) | `apps/api/src/auth/**` |
| Componentes | ingeniero | [componentes/empleados-y-sincronizacion-con-vita.md](componentes/empleados-y-sincronizacion-con-vita.md) | `apps/api/src/empleados/**`, `apps/api/src/seed-empleados-test.ts`, `apps/api/src/auth/guards/jwt-auth.guard.ts` |
| Componentes | ingeniero | [componentes/catalogos.md](componentes/catalogos.md) | `apps/api/src/catalogos/*.controller.ts`, `apps/api/src/catalogos/*.service.ts`, `apps/api/src/catalogos/dto/*.ts`, `apps/api/src/auth/guards/*.ts`, `apps/api/src/auth/decorators/roles.decorator.ts` |
| Componentes | ingeniero | [componentes/asignaciones.md](componentes/asignaciones.md) | `apps/api/src/asignaciones/**`, `apps/api/src/limpieza/limpieza.service.ts` |
| Componentes | ingeniero | [componentes/capturas-y-rechazos.md](componentes/capturas-y-rechazos.md) | `apps/api/src/capturas/**`, `apps/api/src/rechazos/**` |
| Componentes | ingeniero | [componentes/auditoria.md](componentes/auditoria.md) | `apps/api/src/auditoria/**` |
| Componentes | ingeniero | [componentes/limpieza-programada.md](componentes/limpieza-programada.md) | `apps/api/src/limpieza/**` |
| Componentes | ingeniero | [componentes/modelo-de-datos-prisma.md](componentes/modelo-de-datos-prisma.md) | `apps/api/prisma/schema.prisma`, `apps/api/prisma/migrations/**/migration.sql` |
| Componentes | ingeniero | [componentes/aplicacion-web-express-y-ejs.md](componentes/aplicacion-web-express-y-ejs.md) | `apps/web/app.js`, `apps/web/middleware/auth.js`, `apps/web/routes/auth.js`, `apps/web/routes/admin.js`, `apps/web/routes/encargado.js`, `apps/web/routes/consultor.js`, `apps/web/views/**/*.ejs` |
| Referencia | ingeniero | [referencia/endpoints.md](referencia/endpoints.md) | `apps/web/routes/admin.js`, `apps/web/routes/auth.js`, `apps/web/routes/consultor.js`, `apps/web/routes/encargado.js` |
| Referencia | ingeniero | [referencia/entidades.md](referencia/entidades.md) | `apps/api/prisma/schema.prisma` |
| Referencia | ingeniero | [referencia/configuracion.md](referencia/configuracion.md) | `apps/api/src/app.module.ts`, `apps/api/src/empleados/empleados.service.ts`, `apps/web/app.js`, `apps/web/routes/admin.js`, `apps/web/routes/auth.js`, `apps/web/routes/consultor.js`, `apps/web/routes/encargado.js` |
| Referencia | ingeniero | [referencia/tareas.md](referencia/tareas.md) | `apps/api/src/empleados/vita-sync.service.ts`, `apps/api/src/limpieza/limpieza.service.ts` |
| Desarrollo y operación | ingeniero nuevo | [desarrollo/arrancar.md](desarrollo/arrancar.md) | `README.md`, `Makefile`, `package.json`, `infra/docker/**`, `apps/api/src/seed.ts`, `apps/api/src/seed-empleados-test.ts`, `apps/api/src/empleados/vita-sync.service.ts`, `apps/api/prisma/**`, `apps/api/jest.config.js`, `apps/api/src/metricas/metricas.service.spec.ts`, `apps/api/src/rechazos/rechazos.service.spec.ts`, `apps/web/app.js`, `apps/web/routes/admin.js`, `scripts/sql/seed_estandares.sql`, `scripts/backup_pg.sh`, `scripts/restore_pg.sh` |
| Desarrollo y operación | ingeniero nuevo | [desarrollo/flujos.md](desarrollo/flujos.md) | `apps/api/src/**`, `apps/api/prisma/**`, `apps/api/jest.config.js`, `apps/web/app.js`, `apps/web/routes/**`, `apps/web/middleware/**`, `apps/web/views/**`, `apps/web/public/js/**`, `packages/shared/src/**`, `scripts/**`, `Makefile`, `package.json`, `README.md` |
| Desarrollo y operación | ingeniero | [desarrollo/despliegue.md](desarrollo/despliegue.md) | `infra/docker/**`, `Makefile`, `package.json`, `README.md`, `scripts/backup_pg.sh`, `scripts/deploy_smart.sh`, `scripts/restore_pg.sh`, `scripts/sql/seed_estandares.sql`, `apps/api/src/seed.ts`, `apps/api/prisma/**` |
| Errores conocidos y limitaciones | ingeniero | [verdad/errores-conocidos.md](verdad/errores-conocidos.md) | — |
| Errores conocidos y limitaciones | cualquiera | [verdad/limitaciones.md](verdad/limitaciones.md) | — |
| Errores conocidos y limitaciones | ingeniero | [verdad/estado-real.md](verdad/estado-real.md) | — |

## Documentos existentes (no generados por AutoRepo)

Escritos por el equipo. AutoRepo no los modifica.

- [API_CONTRACTS.txt](API_CONTRACTS.txt)
- [ARCHITECTURE.txt](ARCHITECTURE.txt)
- [QR_IMAGE_REVIEW.md](QR_IMAGE_REVIEW.md)
- [RUNBOOK.txt](RUNBOOK.txt)

Este archivo se genera desde `documento.yml`; no se edita a mano.
