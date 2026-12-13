# phoenix-app

Source code, tests and CI for **Project Phoenix**, the e-commerce platform DataQuaint is building for Phoenix Electronics.

| Path | What it is |
|---|---|
| `frontend/` | Storefront (static HTML/JS served by nginx; `/api` is proxied to the product API) |
| `backend/` | Product API (Flask): products, cart, `/healthz`, `/readyz`, `/metrics` |
| `tests/` | Unit tests (pytest) |

The app can run locally with Docker Compose: Nginx serves the frontend, proxies API requests to Flask/Gunicorn, and the backend connects to PostgreSQL.

## Run locally

```bash
pip install -r requirements-dev.txt
pytest -v tests                       # 9 tests
cd backend && python app.py           # API on :8080 using SQLite
```

## Run with Docker Compose

From the project root:

```powershell
docker compose up --build
```

Compose reads the local PostgreSQL settings from `.env` in the project root. That file is ignored by Git; keep it for local development and don't commit it.

Open <http://localhost:8080>. Compose connects the services on its private network:

- The browser reaches Nginx at `localhost:8080`.
- Nginx forwards `/api` requests to `backend:8080`.
- The backend connects to PostgreSQL at `db:5432`.

Stop the running stack with `Ctrl+C`, then run `docker compose down`. The PostgreSQL data is kept in the `postgres_data` named volume. The database credentials in `compose.yaml` are for local development only.

## Environment variables (backend)

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | *(empty → SQLite)* | `postgresql://user:pass@host:5432/db` |
| `APP_VERSION` | `dev` | Shown in UI and metrics; CI sets it to the image tag |
| `ERROR_RATE` | `0` | Fraction of product requests that return 500. Used to simulate a bad canary |

