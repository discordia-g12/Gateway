# ADR-003: Rutas internas de readiness y métricas RED del Gateway

- **Estado:** Aceptado
- **Fecha:** 03/11/2026

## Contexto

Notification-Audit-Metrics (nodo realtime) arma el estado de la plataforma sondeando el `/readyz` de cada
servicio (~28 pedidos por minuto). No llega a todos: Auth-User no se publica fuera de la red de Docker de edge
y Payments solo acepta tráfico desde edge. Kong sí llega a todos.

Además faltaban métricas del tráfico entrante (pedidos, errores y latencia por servicio y ruta), y Kong es el
punto por el que pasa todo.

## Decisión

- **Una ruta por servicio** en el proxy: `/internal/readyz/<servicio>` → `/readyz` de ese servicio. Solo
  `GET`, path exacto, timeouts de 2 s y sin reintentos.
- **Solo IPs privadas** (`ip-restriction`; el resto recibe `403`) y sin headers de identidad.
- **Estado para el staff** en `/api/v1/admin/status` (Notification-Audit), con las reglas del ADR-002.
- **Métricas con el plugin global `prometheus`**, leídas solo desde el Status API (`:8100/metrics`). Ninguna
  ruta del proxy expone `/metrics`.
- **Cardinalidad acotada:** sin consumer, sin labels por path ni por usuario.

### Por qué la ruta interna es segura

En producción el 443 de edge solo acepta conexiones de Cloudflare, y Kong toma la IP del cliente de
`CF-Connecting-IP`, que Cloudflare pisa con la IP real (siempre pública): desde internet la respuesta es
`403`. Una conexión directa desde la VPC no viene de una IP de confianza, así que Kong ignora ese header y ve
la IP privada del nodo, que está permitida.

Esto vale mientras Kong vea como origen la IP de Cloudflare. Hoy Docker publica el puerto con DNAT y conserva
el origen; si el tráfico entrara por `docker-proxy`, Kong vería una IP `172.x` y la ruta quedaría abierta. Se
verifica pidiendo `https://api.discordia.lol/internal/readyz/auth` desde afuera: tiene que dar `403`. Lo
expuesto, en todo caso, es solo el `/readyz`, sin datos de usuarios.

## Alternativas descartadas

- **Publicar Auth y Payments a la VPC:** abre servicios que hoy solo ve Kong, contra la regla 3 del ADR-002.
- **Un puerto por servicio entre nodos:** más reglas de Security Group y servicios alcanzables sin Kong.
- **Un listener aparte para lo interno:** Kong no ata rutas a un listener, así que la `ip-restriction` haría
  falta igual.
- **`/metrics` por una ruta del proxy con auth:** un error en la ruta lo publica a internet.

## Consecuencias

- Un servicio colgado aparece caído a los 2 s y no frena el sondeo.
- El sondeo cuenta para el rate limiting global (la IP del nodo realtime). Si se suman sondeos, estas rutas
  van a necesitar un límite propio.
- Las rutas internas también generan métricas (`route="internal-readyz-*"`), filtrables en los dashboards.
- Depende del orquestador: Security Groups (realtime → edge 443 e infra → edge 8100), el puerto 8100 en el
  compose y el scrape en `observability`.
- Notification llama a edge por IP privada y el certificado no coincide: tiene que confiar en ese certificado
  puntualmente, sin desactivar la verificación TLS.
- Cada servicio nuevo suma su ruta `internal-readyz-*` y su caso en `tests/test_kong_config.py`.
