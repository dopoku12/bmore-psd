# Infrastructure (Infra)

The application is split into two services: a Flask API and a static React frontend. The frontend makes requests to the API under `/api`.

## Local orchestration

`docker-compose.yml` builds and runs both services:

- **Server:** built from `server/Dockerfile`, runs Flask through Gunicorn on port `8000`.
- **Client:** built from `client/Dockerfile`, builds the Vite app and serves the static output with Nginx on port `3000` (container port `80`).

The client service depends on the server service. Nginx serves the frontend and reverse-proxies `/api/` requests to the server container. It also falls back to `index.html` for client-side routes.

## Development and configuration

Vite's development server proxies `/api` requests to the API on port `8000`. In a built frontend, `VITE_API_URL` can be set at build time to change the API base URL; if unset, the frontend uses `/api`.

There is no database or persistent application storage. The backend fetches public data from Baltimore ArcGIS services and keeps short-lived, process-local caches in memory. Those caches are rebuilt after a server restart and are not shared between server workers.

## Main infrastructure files

- `docker-compose.yml` — local multi-service definition and exposed ports.
- `server/Dockerfile` — Python API image and Gunicorn startup.
- `client/Dockerfile` — frontend build and Nginx runtime image.
- `client/nginx.conf` — static-site fallback and API reverse proxy.
- `client/vite.config.ts` — local development API proxy.
