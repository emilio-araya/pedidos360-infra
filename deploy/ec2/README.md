# Despliegue en EC2 (demo con Caddy)

Configuración de producción usada en la instancia EC2 `pedidos360-backend` (Ubuntu 24.04) junto al `docker-compose.yml` raíz.

## Archivos

- `docker-compose.ec2.yml`: override de Compose que agrega el servicio `caddy` (`caddy:2-alpine`, contenedor `pedidos360-caddy`) en la red `edge`, publicando los puertos `80` y `443` con volúmenes persistentes `caddy_data` y `caddy_config`.
- `Caddyfile`: reverse proxy HTTPS (Let's Encrypt) para `pedidos360-emilio.duckdns.org`. Enruta `/api/*` y `/aws/api/*` hacia `bff:8080` y el resto hacia `frontend:80`, con cabeceras de seguridad (`Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy`).

## Ubicación del `Caddyfile` en el host

`docker-compose.ec2.yml` monta el archivo directamente desde `/home/ubuntu/pedidos360-infra/deploy/ec2/Caddyfile` hacia `/etc/caddy/Caddyfile:ro` dentro del contenedor `pedidos360-caddy` (Caddy no corre como servicio `systemd` en el host).

## Variables de entorno (`.env` en la instancia)

Ni `docker-compose.ec2.yml` ni `Caddyfile` introducen variables propias adicionales; utilizan el `.env` del servidor (no versionado) con las mismas claves definidas en `.env.example` (`ORACLE_*`, `CATALOG_DB_*`, `ORDERS_DB_*`, `RABBITMQ_*`, `KAFKA_CLUSTER_ID`, `MAIL_*`, `FRONTEND_PUBLIC_URL`, `ENTRA_*`, `COGNITO_*`, `CORS_ALLOWED_ORIGINS`, etc.).

## Arranque en la instancia

```bash
cd ~/pedidos360-infra

# Stack completo con Caddy
docker compose -f docker-compose.yml -f deploy/ec2/docker-compose.ec2.yml up -d

# Sólo Kafka y su inicialización de tópicos
docker compose -f docker-compose.yml -f deploy/ec2/docker-compose.ec2.yml up -d kafka kafka-init kafka-ui
```
