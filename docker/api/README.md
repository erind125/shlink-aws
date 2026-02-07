
# Shlink API
Shlink API - Docker

Ky folder përmban Dockerfile për Shlink API.
Përshkrim

    API-ja menaxhon krijimin e link-eve dhe redirection.
    Ky container është stateless:
        Nuk ruan të dhëna brenda container-it.
        Të dhënat ruhen në database (db service).

## Image

- `shlinkio/shlink:stable`

## Environment Variables

Configured via `.env`:

- `DB_DRIVER=mysql`
- `DB_HOST=shlink-db`
- `DB_PORT=3306`
- `DB_NAME=shlink`
- `DB_USER=shlink`
- `DB_PASSWORD=example`

## Usage

```bash
docker compose up -d api
docker logs -f shlink-api

Health check: curl http://localhost:8080/health

Generate short URL: POST /short-urls
