# Shlink Web UI - Docker

Ky folder përmban Dockerfile për Shlink Web UI.

## Përshkrim
- Web UI ofron ndërfaqen për përdorues dhe admin.
- Ky container është **stateless**:
  - Nuk ruan të dhëna, lexon të dhëna nga API.

# Shlink Web Client

## Image

- `shlinkio/shlink-web-client:3.7.0`

## Environment Variables

Configured via `.env`:

- `API_URL=http://shlink-api:8080`
- `DEFAULT_DOMAIN=localhost`
- `IS_HTTPS_ENABLED=false`

## Usage

docker compose up -d web
docker logs -f shlink-web

