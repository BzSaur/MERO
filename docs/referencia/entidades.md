# Entidades

**En pocas palabras.** Qué información guarda el sistema y cómo se relaciona entre sí. Cada entidad es una tabla de la base con sus campos.

Entidades persistentes que declara el esquema: 12 modelos y 2 enumeraciones. Las relaciones entre entidades están en [datos](../arquitectura/datos.md).

## MeroActividadIndirecta

Declarada en `apps/api/prisma/schema.prisma:96`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `nombre` | String |  |
| `descripcion` | String (opcional) |  |
| `activo` | Boolean | por defecto true |
| `createdAt` | DateTime | por defecto now() |
| `updatedAt` | DateTime |  |
| `createdBy` | Int (opcional) |  |

Relaciones: `asignaciones` con MeroAsignacion (varios).

## MeroArea

Declarada en `apps/api/prisma/schema.prisma:26`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `nombre` | String |  |
| `descripcion` | String (opcional) |  |
| `activo` | Boolean | por defecto true |
| `createdAt` | DateTime | por defecto now() |
| `updatedAt` | DateTime |  |
| `createdBy` | Int (opcional) |  |

Relaciones: `subtareas` con MeroSubtarea (varios); `asignaciones` con MeroAsignacion (varios); `usuarios` con MeroUsuario (varios); `resumenes` con MeroResumenBimestral (varios).

## MeroAsignacion

Declarada en `apps/api/prisma/schema.prisma:151`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `empleadoId` | Int |  |
| `encargadoId` | Int (opcional) |  |
| `areaId` | Int (opcional) |  |
| `subtareaId` | Int (opcional) |  |
| `modeloId` | Int (opcional) |  |
| `tipo` | TipoAsignacion | por defecto DIRECTA |
| `actividadIndirectaId` | Int (opcional) |  |
| `fecha` | DateTime |  |
| `horaInicio` | String |  |
| `horaFin` | String (opcional) |  |
| `duracionMinutos` | Int (opcional) |  |
| `activa` | Boolean | por defecto true |
| `createdAt` | DateTime | por defecto now() |
| `updatedAt` | DateTime |  |

Relaciones: `empleado` con MeroEmpleado; `encargado` con MeroUsuario; `area` con MeroArea; `subtarea` con MeroSubtarea; `modelo` con MeroModelo; `actividadIndirecta` con MeroActividadIndirecta; `capturas` con MeroCaptura (varios).

## MeroAuditoria

Declarada en `apps/api/prisma/schema.prisma:247`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `usuarioId` | Int |  |
| `accion` | String |  |
| `tabla` | String |  |
| `registroId` | Int |  |
| `datosAntes` | Json (opcional) |  |
| `datosDespues` | Json (opcional) |  |
| `ip` | String |  |
| `timestamp` | DateTime | por defecto now() |

## MeroCaptura

Declarada en `apps/api/prisma/schema.prisma:183`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `asignacionId` | Int |  |
| `slotHora` | Int |  |
| `cantidad` | Int |  |
| `capturadoPor` | Int |  |
| `createdAt` | DateTime | por defecto now() |
| `updatedAt` | DateTime |  |

Relaciones: `asignacion` con MeroAsignacion; `encargado` con MeroUsuario; `rechazos` con MeroRechazo (varios).

## MeroEmpleado

Declarada en `apps/api/prisma/schema.prisma:112`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `idVita` | Int | única |
| `uuidQr` | String | única |
| `nombre` | String |  |
| `apellidos` | String (opcional) |  |
| `idAreaVita` | Int (opcional) |  |
| `activo` | Boolean | por defecto true |
| `createdAt` | DateTime | por defecto now() |
| `updatedAt` | DateTime |  |

Relaciones: `asignaciones` con MeroAsignacion (varios); `resumenes` con MeroResumenBimestral (varios).

## MeroEstandar

Declarada en `apps/api/prisma/schema.prisma:77`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `subtareaId` | Int |  |
| `modeloId` | Int |  |
| `piezasPorHora` | Float |  |
| `vigenteDesde` | DateTime |  |
| `createdAt` | DateTime | por defecto now() |
| `updatedAt` | DateTime |  |
| `createdBy` | Int (opcional) |  |

Relaciones: `subtarea` con MeroSubtarea; `modelo` con MeroModelo.

## MeroModelo

Declarada en `apps/api/prisma/schema.prisma:61`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `nombreSku` | String |  |
| `descripcion` | String (opcional) |  |
| `activo` | Boolean | por defecto true |
| `createdAt` | DateTime | por defecto now() |
| `updatedAt` | DateTime |  |
| `createdBy` | Int (opcional) |  |

Relaciones: `estandares` con MeroEstandar (varios); `asignaciones` con MeroAsignacion (varios); `resumenes` con MeroResumenBimestral (varios).

## MeroRechazo

Declarada en `apps/api/prisma/schema.prisma:203`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `capturaId` | Int |  |
| `cantidad` | Int |  |
| `motivo` | String (opcional) |  |
| `registradoPor` | Int |  |
| `createdAt` | DateTime | por defecto now() |

Relaciones: `captura` con MeroCaptura; `encargado` con MeroUsuario.

## MeroResumenBimestral

Declarada en `apps/api/prisma/schema.prisma:219`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `periodoInicio` | DateTime |  |
| `periodoFin` | DateTime |  |
| `empleadoId` | Int |  |
| `areaId` | Int |  |
| `subtareaId` | Int |  |
| `modeloId` | Int |  |
| `totalPiezas` | Int |  |
| `totalRechazos` | Int | por defecto 0 |
| `minutosIndirectos` | Int | por defecto 0 |
| `horasActivas` | Float |  |
| `empleadosCount` | Int |  |
| `createdAt` | DateTime | por defecto now() |

Relaciones: `empleado` con MeroEmpleado; `area` con MeroArea; `subtarea` con MeroSubtarea; `modelo` con MeroModelo.

## MeroSubtarea

Declarada en `apps/api/prisma/schema.prisma:43`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `areaId` | Int |  |
| `nombre` | String |  |
| `descripcion` | String (opcional) |  |
| `activo` | Boolean | por defecto true |
| `createdAt` | DateTime | por defecto now() |
| `updatedAt` | DateTime |  |
| `createdBy` | Int (opcional) |  |

Relaciones: `area` con MeroArea; `estandares` con MeroEstandar (varios); `asignaciones` con MeroAsignacion (varios); `resumenes` con MeroResumenBimestral (varios).

## MeroUsuario

Declarada en `apps/api/prisma/schema.prisma:131`.

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Int | llave, por defecto autoincrement() |
| `nombre` | String |  |
| `email` | String | única |
| `passwordHash` | String |  |
| `rol` | Rol |  |
| `areaId` | Int (opcional) |  |
| `createdAt` | DateTime | por defecto now() |
| `updatedAt` | DateTime |  |

Relaciones: `area` con MeroArea; `asignaciones` con MeroAsignacion (varios); `capturas` con MeroCaptura (varios); `rechazos` con MeroRechazo (varios).

## Enumeraciones

| Enum | Valores | Dónde |
|---|---|---|
| `Rol` | ADMIN, ENCARGADO, CONSULTOR | `apps/api/prisma/schema.prisma:13` |
| `TipoAsignacion` | DIRECTA, INDIRECTA | `apps/api/prisma/schema.prisma:19` |
