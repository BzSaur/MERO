# Roles

**En pocas palabras.** Quién puede hacer qué en el sistema. Cada persona entra con un rol, y el rol decide qué pantallas y operaciones tiene a la mano.

Roles que reconoce el sistema. Vienen de la enumeración `Rol` en `apps/api/prisma/schema.prisma:13`. "Rutas" cuenta las que piden ese rol de forma explícita; además, 5 rutas tras el inicio de sesión no piden rol y las puede usar cualquier usuario autenticado (detalle en [endpoints](../referencia/endpoints.md)).

| Rol | Rutas | Ejemplos |
|---|---|---|
| `ADMIN` | 49 | `GET /admin`, `GET /admin/auditoria`, `GET /admin/catalogos/actividades-indirectas` |
| `ENCARGADO` | 12 | `GET /encargado`, `GET /encargado/asignar`, `POST /encargado/asignar/:id/finalizar` |
| `CONSULTOR` | 2 | `GET /consultor`, `GET /consultor/historico` |
