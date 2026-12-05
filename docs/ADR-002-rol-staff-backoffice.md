# ADR-002: Rol staff y acceso al backoffice de la plataforma

- **Estado:** Aceptado
- **Fecha:** 28/10/2026

## Contexto

La consigna pide un **backoffice web** como componente aparte del cliente web, para el staff de la plataforma
(suspender usuarios y servidores, expedientes, métricas globales, estado e incidentes). El staff es un rol
global, independiente de los roles de cada servidor, y tiene que poder otorgarse por fuera de la interfaz.

Ya existían la Action de login, que pone `app_metadata.role` en el access token, y `auth0_validator.lua`, que
verifica el token, exige el rol de la ruta y borra los headers `X-User-*` del cliente (ADR-001).

## Decisión

| Tema | Decisión |
|------|----------|
| Fuente del rol | `app_metadata.role` de Auth0 (`"user"` o `"staff"`), que solo se cambia desde el Dashboard o la Management API. **Nunca** `user_metadata`: el usuario puede editar el suyo |
| Transporte | Claim `https://discordia.app/role` del access token. Sin otro claim ni otro nombre de rol |
| Autorización | Solo el backend: Kong exige `validate("staff", false)` y el servicio vuelve a chequear `X-User-Role` |
| App | `apps/backoffice` en el monorepo de Discordia-WebApp, en `backoffice.discordia.lol` (proyecto de Cloudflare Pages propio). Solo web |
| Login | Aplicación de Auth0 propia, misma audience que la web. La Action rechaza ahí a quien no es staff (`staff_only`). La pantalla de login se decide en el [ADR-03 de Discordia-WebApp](https://github.com/discordia-g12/Discordia-WebApp/blob/develop/docs/ADR-03-Login-Backoffice.md) |
| Interfaz | Lee el claim del access token (no del ID token, que no es lo que valida Kong) **solo para mostrar u ocultar**. El token vive en memoria |

El dominio aparte aísla la sesión del staff (un XSS en la web no la alcanza), permite rechazar en Auth0 a
quien no es staff, admite headers más estrictos y se despliega sin tocar la app de los usuarios.

Ocultar pantallas en el front no protege nada: el código corre en el navegador y el usuario puede forzar
cualquier chequeo. La protección es que los datos llegan solo por la API, donde un token falso recibe `401` y
uno de usuario común `403`.

### Reglas para los endpoints del backoffice (§4)

Checklist para cada PR que agregue un endpoint de staff:

1. **Ruta propia en Kong con `validate("staff", false)`** (`/api/v1/admin/...`). Nunca dentro de una ruta con
   `validate(nil, ...)`.
2. **El servicio también chequea el rol** y responde `403` si `X-User-Role != "staff"`.
3. **Los servicios solo aceptan tráfico de Kong:** quien llegue directo puede mandar `X-User-Role: staff`. En
   producción lo garantizan los Security Groups (`infra/terraform` del orquestador).
4. **Nada de datos de staff en endpoints comunes** (por ejemplo, email o suspensión de otros usuarios).
5. **Nada de datos reales en el front:** todo se pide a la API.
6. **Auditoría de cada acción de staff:** quién, qué, sobre quién, motivo y fecha, por el Outbox hacia
   Notification-Audit.
7. **El front muestra bien un `401` o un `403`**, además de los estados de carga y error.
8. **Tests por ruta nueva:** sin token `401`, con rol `user` `403`, con `staff` `200`, en el Gateway y en el
   servicio.
9. **Suspender un usuario** sigue el
   [ADR-002 de Auth-User-Service](https://github.com/discordia-g12/Auth-User-Service/blob/develop/docs/ADR-002-suspension-usuarios.md):
   sin la lista de bloqueados en Redis, el suspendido usa su token hasta que vence.

## Alternativas descartadas

- **Pantalla dentro de la web y mobile:** fue el primer prototipo. La consigna pide un componente aparte, y
  compartir origen expone la sesión del staff a cualquier falla de la web.
- **Ruta `/admin` en la web:** mismo problema de origen y sin login propio en Auth0.
- **Repo aparte:** duplicaría el cliente de la API, los tokens de diseño y los componentes.
- **RBAC de Auth0 en un claim nuevo:** dos esquemas en paralelo pueden hacer que el front y Kong no coincidan.
- **Leer el rol del ID token:** la interfaz podría mostrar algo que el Gateway rechaza, o al revés.
- **Endpoint `/me` con el rol:** una llamada más para algo que ya trae el token.

## Consecuencias

- Un solo lugar define quién es staff (`app_metadata.role`); lo hacen cumplir Kong y cada servicio.
- El rol queda fijo en el token: un cambio se ve al volver a entrar, y quien pierde `staff` lo conserva hasta
  que el token venza o se revoquen sus sesiones. Conviene un access token de vida corta.
- Suma un proyecto de Cloudflare Pages, una aplicación en Auth0 y dos orígenes en el CORS de Kong.
- Depende de que la Action esté desplegada: sin ella todos quedan como `"user"`.
