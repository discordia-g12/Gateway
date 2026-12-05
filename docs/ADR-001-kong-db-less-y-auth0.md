# ADR-001: Kong en modo DB-less y Auth0 como proveedor de identidad

- **Estado:** Aceptado
- **Fecha:** 07/09/2026

## Contexto

Discordia es una arquitectura de microservicios y necesita un único punto de entrada que enrute el tráfico y
resuelva lo transversal: CORS, rate limiting, correlation IDs y autenticación. Había dos preguntas:

1. **Despliegue de Kong:** con base de datos (PostgreSQL) o DB-less con configuración declarativa, sabiendo
   que rutas y servicios son estáticos y conocidos de antemano.
2. **Identidad:** quién emite las credenciales de los usuarios y cómo verifica el Gateway los tokens antes de
   reenviar el pedido.

## Decisión

- **Kong DB-less.** Servicios, rutas y plugins viven en un único `kong.yml` versionado en Git.
- **Auth0 como Identity Provider externo.** Registro, login, recupero de contraseña, MFA, sesiones y emisión
  de tokens son de Auth0. Discordia no guarda contraseñas; los servicios identifican al usuario a partir del
  claim `sub` de un access token ya verificado.
- **Verificación en el Gateway** con un módulo Lua propio (`auth0_validator.lua`, como `pre-function` en cada
  ruta protegida) sobre `lua-resty-openidc`: firma RS256 contra la JWKS pública del tenant, sin secretos
  compartidos, y chequeo de `iss`, `aud` y `sub`.
- **Identidad hacia los servicios** en headers `X-User-*`. El rol sale de un claim propio
  (`https://discordia.app/role`) que agrega una Action de Auth0; las rutas de staff responden `403` sin él.
- Dominio, audience y nombres de claims se configuran por variables de entorno.
- Solo las rutas WebSocket aceptan el token por query string (`?token=`), porque el handshake del navegador no
  admite headers propios. En REST va solo por header, para no dejar credenciales en logs, historial ni
  `Referer`.

## Alternativas descartadas

- **Kong con PostgreSQL:** otra base que mantener, respaldar y migrar, y otro punto de falla. No hacen falta
  consumers ni credenciales gestionadas por Kong.
- **Identidad propia (Auth-User-Service como emisor):** implica hashing de contraseñas, recupero, 2FA y todo
  el ciclo de vida de credenciales. Auth0 ya lo resuelve de forma auditada.
- **Plugin `openid-connect` de Kong:** es exclusivo de Kong Enterprise.
- **Plugins comunitarios (`kong-oidc` y otros):** poco uso y mantenimiento incierto. El equipo tiene que poder
  explicar todo el código: se prefirió un módulo propio y chico sobre una librería madura.
- **Verificar la JWKS a mano:** reimplementar descarga, caché, rotación de claves y conversión JWK→PEM es
  criptografía sensible que `lua-resty-openidc` ya resuelve.
- **RBAC nativo de Auth0 (claim `permissions`):** más granular, pero más configuración de la que justifica un
  único corte (usuario o staff). A reevaluar si hacen falta más niveles.

## Consecuencias

- Rutas y políticas se versionan y se despliegan por CI/CD; el entorno es reproducible.
- Auth-User-Service se limita a los datos propios de Discordia (perfil, avatar, estado).
- Validar tokens depende de alcanzar la JWKS de Auth0. La caché de `lua-resty-openidc` permite seguir
  validando mientras no aparezca un `kid` nuevo.
- Los clientes tienen que pedir el `audience` correcto: sin él Auth0 emite un token opaco.
- El rate limiting del Gateway no protege el login: la fuerza bruta queda en la Attack Protection de Auth0.
- La validación no consulta a Auth0 en cada pedido: un token comprometido sirve hasta que vence, así que su
  vida tiene que ser corta. La excepción son las cuentas suspendidas, que el Gateway rechaza con una lista en
  Redis ([ADR-002 de Auth-User-Service](https://github.com/discordia-g12/Auth-User-Service/blob/develop/docs/ADR-002-suspension-usuarios.md)).
- El nombre del claim de rol tiene que coincidir entre la Action de Auth0 y `AUTH0_ROLE_CLAIM`.
