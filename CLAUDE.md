# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Layout

This is the [Full Stack FastAPI Template](https://github.com/fastapi/full-stack-fastapi-template): a FastAPI + PostgreSQL backend and a React/TypeScript frontend, wired together through an auto-generated API client.

- `backend/` — FastAPI app (Python 3.14, managed with **uv**). Code lives in `backend/app/`.
- `frontend/` — React 19 + Vite + TypeScript SPA (managed with **Bun**). Code lives in `frontend/src/`.
- `compose.yml` / `compose.override.yml` / `compose.traefik.yml` — Docker Compose stacks. The override adds live-reload volume mounts and a local Traefik for development.
- `scripts/` — cross-cutting scripts (client generation, full-stack test runs).
- Docs worth reading: `development.md` (Docker Compose workflow, local domains, `.env`), `backend/README.md`, `frontend/README.md`, `deployment.md`.

## Core Architecture

### The OpenAPI → client contract (most important cross-cutting concern)

The frontend does **not** hand-write API calls. `frontend/src/client/` is generated from the backend's OpenAPI schema via `@hey-api/openapi-ts`. **Any change to backend routes, request/response models, or `tags` must be followed by regenerating the client**, or the frontend will be out of sync:

```bash
bash ./scripts/generate-client.sh   # exports openapi.json from the running app, regenerates client, lints
```

Backend route operations get predictable client method names because `app/main.py` sets `custom_generate_unique_id` to `"{tag}-{name}"`. The generator turns each tag into a `{Tag}Service` class (e.g. `ItemsService.readItems`). Changing a route's first `tag` or its function name **renames the generated client method** and breaks call sites.

### Backend model pattern (SQLModel)

`backend/app/models.py` holds all data models in one file, following a layered SQLModel convention — for each entity there is a `*Base` (shared fields), a table model (`table=True`), input models (`*Create`, `*Update`, `*Register`), and public output models (`*Public`, `*sPublic`). Input/output models are distinct from the table model on purpose (e.g. passwords never appear in `*Public`). When adding a field, update the relevant layer(s), not just the table model.

### Backend request flow

- `app/main.py` builds the `FastAPI` app, CORS, and Sentry.
- `app/api/main.py` aggregates route modules into `api_router`. The `private` router is only mounted when `ENVIRONMENT == "local"` (test-only endpoints).
- `app/api/routes/` — one module per resource (`users`, `items`, `login`, `utils`, `private`).
- `app/api/deps.py` — FastAPI dependencies as reusable `Annotated` types: `SessionDep` (DB session), `CurrentUser` (JWT-authenticated user), `get_current_active_superuser`. Prefer these over re-declaring `Depends(...)`.
- `app/crud.py` — DB create/read/update helpers; keep raw SQLModel queries here rather than in route handlers.
- `app/core/config.py` — `Settings` (pydantic-settings) loaded from the **top-level `../.env`** (one level above `backend/`). `app/core/db.py` — engine + initial superuser seeding. `app/core/security.py` — JWT + password hashing.

### Database migrations (Alembic)

Migrations live in `backend/app/alembic/versions/` and are auto-generated from `models.py`. After changing a model you must create and apply a revision (run inside the backend container):

```bash
docker compose exec backend bash
alembic revision --autogenerate -m "describe change"
alembic upgrade head
```

`scripts/prestart.sh` runs `alembic upgrade head` on startup, so committed revisions are applied automatically when the stack boots.

### Frontend structure

- `src/routes/` — TanStack Router file-based routes. `routeTree.gen.ts` is **generated** by the router plugin (do not edit by hand). Authenticated pages live under `src/routes/_layout/`.
- `src/client/` — **generated**, do not edit.
- `src/components/ui/` — shadcn/ui primitives (see `components.json`); other `src/components/` subfolders are feature components. `src/hooks/` — custom hooks. Data fetching uses TanStack Query.

## Common Commands

### Full stack (Docker Compose, from repo root)

```bash
docker compose watch          # start the whole stack with live reload
docker compose logs backend   # tail a service's logs
docker compose down -v        # stop and wipe volumes (also cleans E2E test data)
```

Dev URLs: frontend `http://localhost:5173`, backend `http://localhost:8000`, Swagger `http://localhost:8000/docs`, Adminer `http://localhost:8080`, MailCatcher `http://localhost:1080`, Traefik `http://localhost:8090`. Services use the same ports as their local dev servers, so you can `docker compose stop <service>` and run it locally instead.

### Backend (run from `backend/`)

```bash
uv sync                        # install deps into .venv
source .venv/bin/activate
fastapi dev app/main.py        # local dev server (needs a reachable Postgres)

bash scripts/test.sh           # run pytest with coverage (writes htmlcov/)
bash scripts/lint.sh           # mypy + ty + ruff check + ruff format --check
bash scripts/format.sh         # ruff --fix + ruff format

# run a single test / stop on first failure (against the running stack):
docker compose exec backend bash scripts/tests-start.sh -x
docker compose exec backend bash scripts/tests-start.sh tests/api/routes/test_items.py -k test_create_item
```

Backend linting is strict: `mypy --strict`, `ty check`, and `ruff` (note `print()`/`T201` is disallowed — use logging).

### Frontend (run from `frontend/`, or use root Bun workspace scripts)

```bash
bun install
bun run dev                    # Vite dev server on :5173
bun run build                  # tsc + vite build
bun run lint                   # biome check --write (lint + format via Biome)
bun run generate-client        # regenerate client from an existing openapi.json

bunx playwright test           # E2E tests (requires the Docker stack running)
bunx playwright test --ui
```

From the repo root, `bun run dev|lint|test` proxy to the `frontend` workspace.

## Conventions & Gotchas

- **After any backend API change, regenerate the frontend client** (see above) or the frontend breaks silently at runtime/build.
- Backend `Settings` reads the **root** `.env`, not `backend/.env`. Values like `SECRET_KEY`, `FIRST_SUPERUSER_PASSWORD`, `POSTGRES_PASSWORD` default to `changethis` and must be changed for any non-local use.
- Linting/formatting is enforced via `prek` pre-commit hooks (`.pre-commit-config.yaml`): ruff for Python, Biome for the frontend. Install with `uv run prek install -f` (from `backend/`); run everything with `uv run prek run --all-files`.
- Never hand-edit generated files: `frontend/src/client/**`, `frontend/src/routeTree.gen.ts`, `backend/app/alembic/versions/**` (regenerate instead).
- Email templates: edit `.mjml` sources in `backend/app/email-templates/src/` and export the built HTML into `build/` (MJML), not the HTML directly.
