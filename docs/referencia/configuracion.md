# Configuración

**En pocas palabras.** Lo que hay que definir en cada instalación para que el sistema arranque y se conecte con lo que necesita. Aquí están los nombres de las variables, nunca sus valores.

Variables de entorno que el código lee o que el proyecto declara. Los valores no se documentan: viven en el entorno de cada instalación.

| Variable | Dónde se lee | Por defecto | Declarada en |
|---|---|---|---|
| `API_PORT` | ningún archivo la lee |  | .env.example, docker-compose |
| `API_PREFIX` | ningún archivo la lee |  | .env.example |
| `API_URL` | `apps/web/routes/admin.js:6`, `apps/web/routes/auth.js:5`, `apps/web/routes/consultor.js:9` | `'http://localhost:3000/api'` | .env.example, docker-compose |
| `APP_NAME` | `apps/web/app.js:64` | `'MERO'` | no declarada |
| `CLOUDFLARE_TUNNEL_TOKEN` | ningún archivo la lee |  | .env.example, docker-compose |
| `CORS_ORIGIN` | ningún archivo la lee |  | .env.example |
| `DATABASE_URL` | ningún archivo la lee |  | .env.example, docker-compose |
| `DB_PORT` | ningún archivo la lee |  | .env.example, docker-compose |
| `GRAPH_CLIENT_ID` | ningún archivo la lee |  | .env.example |
| `GRAPH_CLIENT_SECRET` | ningún archivo la lee |  | .env.example |
| `GRAPH_SENDER_USER` | ningún archivo la lee |  | .env.example |
| `GRAPH_TENANT_ID` | ningún archivo la lee |  | .env.example |
| `JWT_EXPIRES_IN` | ningún archivo la lee |  | .env.example |
| `JWT_REFRESH_EXPIRES_IN` | ningún archivo la lee |  | .env.example |
| `JWT_REFRESH_SECRET` | ningún archivo la lee |  | .env.example |
| `JWT_SECRET` | `apps/web/app.js:49` | `'mero-web-secret'` | .env.example |
| `LOG_LEVEL` | ningún archivo la lee |  | .env.example |
| `MAIL_PROVIDER` | ningún archivo la lee |  | .env.example |
| `NODE_ENV` | `apps/api/src/app.module.ts:26`, `apps/api/src/app.module.ts:28` |  | no declarada |
| `POSTGRES_DB` | ningún archivo la lee |  | .env.example, docker-compose |
| `POSTGRES_PASSWORD` | ningún archivo la lee |  | .env.example, docker-compose |
| `POSTGRES_USER` | ningún archivo la lee |  | .env.example, docker-compose |
| `QR_DIR` | `apps/api/src/empleados/empleados.service.ts:32`, `apps/api/src/empleados/empleados.service.ts:33` |  | no declarada |
| `QR_LOGO_PATH` | `apps/api/src/empleados/empleados.service.ts:491` |  | no declarada |
| `SMTP_HOST` | ningún archivo la lee |  | .env.example |
| `SMTP_PASS` | ningún archivo la lee |  | .env.example |
| `SMTP_PORT` | ningún archivo la lee |  | .env.example |
| `SMTP_SECURE` | ningún archivo la lee |  | .env.example |
| `SMTP_USER` | ningún archivo la lee |  | .env.example |
| `VITA_DB_HOST` | ningún archivo la lee |  | .env.example |
| `VITA_DB_NAME` | ningún archivo la lee |  | .env.example |
| `VITA_DB_PASSWORD` | ningún archivo la lee |  | .env.example |
| `VITA_DB_PORT` | ningún archivo la lee |  | .env.example |
| `VITA_DB_USER` | ningún archivo la lee |  | .env.example |
| `WEB_PORT` | `apps/web/app.js:129` | `4000` | .env.example, docker-compose |
| `WEB_SESSION_COOKIE_SECURE` | `apps/web/app.js:19` | `'auto'` | .env.example |
| `WEB_SESSION_MAX_AGE_MINUTES` | `apps/web/app.js:12` |  | no declarada |
