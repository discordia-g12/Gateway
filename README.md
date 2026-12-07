# Discordia — API Gateway

Punto de entrada único de los clientes: valida los access tokens de Auth0, pasa la identidad verificada a los
servicios, aplica rol staff, rate limiting y CORS, y hace proxy a cada microservicio y a LiveKit.
Cómo encaja con el resto: [arquitectura del sistema](https://github.com/discordia-g12/discordia-orchestrator/blob/develop/docs/ARQUITECTURA.md).

## Stack

- **Gateway:** Kong 3.9 en modo DB-less (configuración declarativa).
- **Lógica propia:** Lua, con `lua-resty-openidc` para verificar los JWT.
- **Identidad:** Auth0.
- **Datos:** Redis, para los contadores de rate limiting y la lista de cuentas suspendidas.
- **Mensajería:** no publica ni consume eventos.

```text
kong.yml              servicios, rutas y plugins (plantilla: los destinos son variables)
render-config.sh      entrypoint: completa los destinos y arranca Kong
auth0_validator.lua   verificación del JWT, headers de identidad, suspendidos y rol
gateway_health.lua    /livez y /readyz del Gateway
nginx/                variables de entorno visibles desde Lua y memoria compartida (caché de la JWKS)
auth0/                Action de login (se carga en el dashboard de Auth0, no en Kong)
scripts/ tests/ docs/
```

## Requisitos

- Docker.
- Python 3.12 o superior, solo para los tests.
- Un tenant de Auth0 con una API registrada; los valores del tenant de desarrollo están en `.env.example`.
  En ese tenant:
  - La Action [`auth0/post-login-action.js`](auth0/post-login-action.js) desplegada en el flujo de Login.
    Agrega los claims de email, verificación y rol, y rechaza el login con el email sin verificar. Sin ella
    todos quedan con rol `user`.
  - Para dar rol staff: `app_metadata.role = "staff"` en la cuenta, y volver a iniciar sesión.
  - Secret `BACKOFFICE_CLIENT_ID` en la Action, para rechazar en el backoffice a quien no es staff. La
    aplicación de Auth0 del backoffice se configura según su
    [README](https://github.com/discordia-g12/Discordia-WebApp/blob/develop/apps/backoffice/README.md).

## Correr en local

Para levantarlo con todos los servicios, usar el compose de
[discordia-orchestrator](https://github.com/discordia-g12/discordia-orchestrator)
(`deploy/docker-compose.yml`): queda en `localhost:8000` (HTTP) y `localhost:8443` (TLS autofirmado).

Solo el Gateway. Kong busca a Redis con el nombre `redis` (fijo en `kong.yml`):

```bash
cp .env.example .env
docker build -t discordia-gateway .
docker network create discordia-gateway
docker run -d --name gateway-redis --network discordia-gateway --network-alias redis redis:7-alpine
docker run -d --name gateway --network discordia-gateway --env-file .env -p 8000:8000 -p 127.0.0.1:8100:8100 discordia-gateway
```

Cómo saber que anda:

```bash
curl -i localhost:8000/livez              # 200 {"status":"OK","service":"API Gateway"}
curl -i localhost:8000/api/v1/users/me    # 401 Missing token
curl -s localhost:8100/metrics | head     # métricas de Prometheus
```

- Sin los servicios corriendo, una ruta que llega al destino responde `503`. Para apuntar a uno que corre en
  el host: `-e CHAT_ENGINE_URL=http://host.docker.internal:3000`.
- La configuración va dentro de la imagen: después de cambiar `kong.yml`, un `.lua` o `nginx/`, reconstruir y
  recrear el contenedor.
- Bajar todo: `docker rm -f gateway gateway-redis && docker network rm discordia-gateway`.

## Configuración

| Variable | Default | Descripción |
|----------|---------|-------------|
| `AUTH0_DOMAIN` | — (requerida) | Dominio del tenant. De él salen el issuer y la JWKS |
| `AUTH0_AUDIENCE` | — (requerida) | Identifier de la API en Auth0; el mismo que piden los clientes. Sin dominio o audience, las rutas protegidas responden `500` |
| `AUTH0_ROLE_CLAIM` | `https://discordia.app/role` | Claim del rol |
| `AUTH0_EMAIL_CLAIM` | `https://discordia.app/email` | Claim del email (si falta, `email`) |
| `AUTH0_EMAIL_VERIFIED_CLAIM` | `https://discordia.app/email_verified` | Claim de verificación (si falta, `email_verified`) |
| `GATEWAY_REDIS_HOST` / `GATEWAY_REDIS_PORT` | `redis` / `6379` | Redis de cuentas suspendidas. El de rate limiting es siempre `redis` (fijo en `kong.yml`) |
| `GLOBAL_RATE_LIMIT_MINUTE` | `300` | Límite global por IP, en pedidos por minuto |
| `AUTH_SERVICE_URL` | `http://auth-service:8000` | Auth-User |
| `SERVER_ROLES_URL` | `http://server-roles-service:8080` | Server-Roles |
| `CHAT_ENGINE_URL` | `http://chat-engine-service:3000` | Chat-Engine |
| `VOICE_SIGNALING_URL` | `http://voice-signaling-service:8080` | Voice-Signaling |
| `NOTIFICATION_URL` | `http://notification-service:3000` | Notification-Audit-Metrics |
| `PAYMENTS_URL` | `http://payments-service:8000` | Payments |
| `LIVEKIT_SIGNALING_URL` | `http://livekit:7880` | Señalización de LiveKit |

- `REDIS_HOST` y `REDIS_PORT` están en `.env.example` pero no se usan.
- Una variable nueva que lea un `.lua` tiene que declararse en `nginx/main-env.conf`; si no, `os.getenv()`
  devuelve `nil`.
- Propias de Kong: el Status API escucha en `0.0.0.0:8100` (`KONG_STATUS_LISTEN`). En producción se definen
  además `KONG_SSL_CERT`, `KONG_SSL_CERT_KEY`, `KONG_TRUSTED_IPS` y `KONG_REAL_IP_HEADER` (Cloudflare).

## Tests

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install lupa pytest pyyaml
pytest tests/
```

`test_auth0_validator.py` corre el validador en un Lua embebido (`lupa`) con Kong simulado;
`test_kong_config.py` chequea `kong.yml` (rutas internas, rutas de staff, métricas, rate limit). No hay lint ni
typecheck.

Con un token real, contra un Gateway en `localhost:8000` (pide `.env` y el `client_secret` de la aplicación de
Auth0, que no se commitea):

```bash
./scripts/test-auth-token.sh <client_id> <client_secret> <password> <usuario> /api/v1/users/me
```

## API

El Gateway no tiene OpenAPI propio: las rutas son las de `kong.yml`.

### Rutas

El prefijo llega entero al servicio salvo que diga "se quita". "JWT" es un access token válido; "staff" exige
además `role = staff` (si no, `403`). Todas tienen el límite global por IP salvo donde se indica otro.

| Prefijo | Servicio | Autenticación | Rate limit |
|---------|----------|---------------|------------|
| `/api/v1/users`, `/api/v1/profile` | Auth-User | JWT | global |
| `/api/v1/admin/users` | Auth-User | staff | global |
| `/api/v1/auth/password-reset` (`POST`) | Auth-User | pública | 5/min y 30/h |
| `/api/v1/servers`, `/channels`, `/roles`, `/moderation`, `/invites` | Server-Roles | JWT | global |
| `/api/v1/admin/servers` | Server-Roles | staff | global |
| `/api/v1/chat` (REST y WebSocket; se quita) | Chat-Engine | JWT | global |
| `/api/v1/chat/uploads` (`GET`; se quita, llega a `/uploads`) | Chat-Engine | pública | global |
| `/api/v1/voice` | Voice-Signaling | JWT | global |
| `/ws/voice` (WebSocket) | Voice-Signaling | JWT | global |
| `/livekit` (se quita) | LiveKit | sin JWT: LiveKit valida su propio token | global |
| `/api/v1/payments`, `/points`, `/boosts` (`GET`) | Payments | JWT | global |
| los mismos, `POST` y `DELETE` | Payments | JWT | 30/min |
| `/api/v1/payments/webhooks/mercadopago` (`POST`) | Payments | pública (firma `x-signature` de Mercado Pago, la verifica Payments) | 120/min por IP |
| `/api/v1/notifications` | Notification | JWT | global |
| `/api/v1/servers/{id}/audit-logs`, `/api/v1/servers/{id}/metrics` (`GET`) | Notification | JWT (el servicio verifica permisos en el servidor) | global |
| `/api/v1/audit`, `/api/v1/metrics` | Notification | staff | global |
| `/api/v1/admin/status`, `/admin/incidents`, `/admin/metrics`, `/admin/cases` | Notification | staff | global |
| `/api/v1/servers/{id}/reports` | Notification | usuario (miembros; la cola, moderadores) | global |
| `/api/v1/status` | Notification | pública | global |
| `/internal/readyz/{auth,server-roles,chat,voice,notification,payments}` (`GET`) | `/readyz` de cada uno | solo IPs privadas ([ADR-003](docs/ADR-003-rutas-internas-y-metricas.md)) | global |
| `/livez`, `/readyz` | el Gateway (`/readyz` no verifica Redis) | pública | global |

Plugins globales además del rate limiting: `cors` (web y backoffice, en producción y local),
`correlation-id` (`X-Correlation-ID`), `request-size-limiting` (50 MB) y `prometheus` (solo en
`:8100/metrics`).

### Contrato de cada servicio

| Servicio | Dónde está |
|----------|------------|
| [Auth-User](https://github.com/discordia-g12/Auth-User-Service#readme) | OpenAPI de FastAPI: `/docs` y `/openapi.json` |
| [Server-Roles](https://github.com/discordia-g12/Server-Roles-Core-Service#readme) | OpenAPI de FastAPI: `/docs` y `/openapi.json` |
| [Payments](https://github.com/discordia-g12/Payments-Monetization-Service#readme) | OpenAPI de FastAPI: `/docs` y `/openapi.json` |
| [Notification-Audit-Metrics](https://github.com/discordia-g12/Notification-Audit-Metrics-Service#readme) | `docs/openapi.yaml` |
| [Chat-Engine](https://github.com/discordia-g12/Chat-Engine-Service#readme) | sección API de su README |
| [Voice-Signaling](https://github.com/discordia-g12/Voice-Signaling-Session-Service#readme) | sección API de su README |

Esas rutas de documentación son del servicio, no se publican por el Gateway.

### Autenticación e identidad

- Header `Authorization: Bearer <access_token>`. Las rutas WebSocket aceptan también `?token=`.
- Se verifican firma RS256 (JWKS en caché una hora), `exp`, `iss`, `aud` y `sub`.
- Una cuenta suspendida recibe `403` (`account-suspended`) aunque su token siga vigente. La lista la escribe
  Auth-User en Redis; si Redis no responde, el pedido pasa y queda en el log.
- Las rutas que usan el validador (y las públicas de password reset, status e internas) borran los `X-User-*`
  que mande el cliente. `/api/v1/chat/uploads` y `/livekit` no.
- Los errores del validador salen como `application/problem+json`.

| Header hacia el servicio | Valor |
|--------------------------|-------|
| `X-User-Id` | `sub`; con email verificado, el id que devuelve Auth-User (`/api/v1/users/resolve-identity`) para unificar identidades |
| `X-User-Email` | claim de email; si no viene, no se envía |
| `X-User-Email-Verified` | `"true"` o `"false"` |
| `X-User-Role` | claim de rol, `"user"` por defecto |

## Deploy

[`.github/workflows/ci.yml`](.github/workflows/ci.yml): en push y PR a `main` y `develop` corre los tests,
construye la imagen y valida la configuración (`kong config parse`). En push la publica en
`ghcr.io/discordia-g12/gateway`, y en `main` la despliega en el nodo edge con el workflow del orquestador.

## Documentación

- [ADR-001: Kong DB-less y Auth0](docs/ADR-001-kong-db-less-y-auth0.md): por qué sin base y cómo se valida la identidad.
- [ADR-002: Rol staff y backoffice](docs/ADR-002-rol-staff-backoffice.md): quién es staff y reglas para sus endpoints.
- [ADR-003: Rutas internas y métricas](docs/ADR-003-rutas-internas-y-metricas.md): sondeo de `/readyz` y Prometheus.
