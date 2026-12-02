# Take-home challenge templates

[![CI](https://github.com/luisgermr/take-home-templates/actions/workflows/ci.yml/badge.svg)](https://github.com/luisgermr/take-home-templates/actions/workflows/ci.yml)
[![Coverage Status](https://coveralls.io/repos/github/luisgermr/take-home-templates/badge.svg?branch=main)](https://coveralls.io/github/luisgermr/take-home-templates?branch=main)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![api-nest](https://img.shields.io/github/v/release/luisgermr/take-home-templates?filter=api-nest-v*&label=api-nest&sort=semver)](https://github.com/luisgermr/take-home-templates/releases?q=api-nest&expanded=true)
[![api-fastapi](https://img.shields.io/github/v/release/luisgermr/take-home-templates?filter=api-fastapi-v*&label=api-fastapi&sort=semver)](https://github.com/luisgermr/take-home-templates/releases?q=api-fastapi&expanded=true)
[![web](https://img.shields.io/github/v/release/luisgermr/take-home-templates?filter=web-v*&label=web&sort=semver)](https://github.com/luisgermr/take-home-templates/releases?q=web&expanded=true)

Production-minded starting point for full-stack take-home challenges. One example resource (`tasks`) runs
through every layer, so a new feature is a copy of a known-good path, not a blank page.

| App                           | Stack                                                           | Port                       |
| ----------------------------- | --------------------------------------------------------------- | -------------------------- |
| [`api-nest/`](api-nest)       | Node 24, NestJS 12, TypeORM 1, PostgreSQL                       | 3000                       |
| [`api-fastapi/`](api-fastapi) | Python 3.12, FastAPI, SQLAlchemy 2 (async), Alembic, PostgreSQL | 8000                       |
| [`web/`](web)                 | Angular 21: standalone components, signals, OnPush, zoneless    | 4200 (dev) / 8080 (Docker) |

Both APIs expose **the same HTTP contract**, so the same front works with either. Keep the one the
challenge asks for and delete the other.

## Quick start

```bash
# Everything in Docker (pick ONE backend profile)
docker compose --profile nest up --build       # web http://localhost:8080 · API http://localhost:3000/docs
docker compose --profile fastapi up --build    # web http://localhost:8080 · API http://localhost:8000/docs
docker compose --profile nest down -v          # stop and wipe the DB (each backend owns its schema)
```

Local development (hot reload): start only the DB, then each app.

```bash
cp .env.example .env && docker compose up -d db
cd api-nest && cp .env.example .env && npm ci && npm run start:dev
cd api-fastapi && cp .env.example .env && uv sync && uv run alembic upgrade head \
  && uv run uvicorn app.main:create_app --factory --reload
cd web && cp .env.example .env && npm ci && npm start   # proxies /api to API_TARGET (:3000 or :8000)
```

## API contract

| Method   | Path                              | Result                                                            |
| -------- | --------------------------------- | ----------------------------------------------------------------- |
| `POST`   | `/api/v1/tasks`                   | 201 task · 400 invalid input · 422 domain rule (e.g. blank title) |
| `GET`    | `/api/v1/tasks?limit=20&offset=0` | 200 `{ items, total, limit, offset }`                             |
| `GET`    | `/api/v1/tasks/:id`               | 200 · 404                                                         |
| `PATCH`  | `/api/v1/tasks/:id`               | 200 · 400 · 404                                                   |
| `DELETE` | `/api/v1/tasks/:id`               | 204 · 404                                                         |
| `GET`    | `/api/health`                     | 200 `{ status, db }` (checks the DB)                              |

OpenAPI/Swagger UI: `/docs` on both APIs (JSON at `/docs-json` in Nest, `/openapi.json` in FastAPI).
JSON is camelCase in both. API versioning is by URI (`/api/v1`): a breaking change adds `/api/v2`
next to v1.

## Architecture

Clean Architecture, the same in both backends. Dependencies point inwards only:

```
presentation (HTTP: controllers/routes, DTOs/schemas, error mapping)
      ↓
application (use cases: one class per action)
      ↓
domain (entities, rules, errors, ports)  ←  infrastructure (ORM models, repository, clock, ids)
```

- **Domain** has no framework or ORM imports. Rules (e.g. a title can't be blank) live in the entity.
- **Ports** (`TaskRepository`, `Clock`, `IdGenerator`) are defined by the domain and implemented by
  infrastructure; the module/app factory is the only place that binds them.
- **Errors**: the domain raises `TaskNotFoundError` / `InvalidTaskError`; presentation maps them to
  404 / 422. Input validation (DTOs / Pydantic) returns 400.
- **Schema changes go through migrations** (TypeORM / Alembic), applied on startup. `synchronize`/
  `create_all` are never used.

Front: `features/tasks/` with `data/` (API adapter + model), `state/` (signal store: `signal`,
`computed`, mutations only through methods) and `ui/` (presentational components with `input()` /
`output()`); `tasks-page.ts` is the container. The browser calls a relative `/api`, which is proxied
by the dev server or by nginx (`API_HOST_PORT`), so there are no per-environment builds and no CORS
in Docker.

### SOLID, DRY, YAGNI: where they show up

| Principle             | In this template                                                                                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Single responsibility | One use case per class; presentational vs container components; store vs API adapter                                                                                |
| Open/closed           | New behaviour = new use case / adapter; existing ones don't change                                                                                                  |
| Liskov                | In-memory repo and fakes in tests are drop-in replacements for the real adapters                                                                                    |
| Interface segregation | Small ports (`Clock`, `IdGenerator`, `TaskRepository`), not one big service                                                                                         |
| Dependency inversion  | Use cases depend on ports; adapters are bound in the composition root                                                                                               |
| DRY                   | One HTTP setup (`setup-app.ts`) for app and tests; one TypeORM config for app and CLI; one store helper for loading/error state; Alembic reads the app's `Settings` |
| YAGNI                 | One example module, no generic base repository, no state library, no auth, no cache. Add them when the challenge asks                                               |

## Quality gates

|                   | api-nest                                       | api-fastapi                                                          | web                                                                          |
| ----------------- | ---------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Format            | Prettier                                       | Ruff format                                                          | Prettier                                                                     |
| Lint              | oxlint (type-aware)                            | Ruff                                                                 | ESLint + angular-eslint (standalone, signals, OnPush, control flow enforced) |
| Types             | `tsc --noEmit` (strict)                        | mypy `--strict`                                                      | `tsc --noEmit` (strict)                                                      |
| Unit tests        | Vitest: use cases with in-memory fakes         | pytest: use cases with in-memory fakes                               | Vitest: signal store with a fake API                                         |
| Integration tests | Vitest + Supertest + Testcontainers PostgreSQL | pytest + httpx + Testcontainers PostgreSQL (real Alembic migrations) | Page + components + store + `HttpTestingController`                          |
| Coverage          | `npm run test:cov`                             | `uv run pytest --cov`                                                | `npm run test:cov`                                                           |

Integration tests need Docker running.

```bash
# api-nest
npm run format:check && npm run lint && npm run typecheck && npm test && npm run test:int
# api-fastapi
uv run ruff format --check . && uv run ruff check . && uv run mypy src tests && uv run pytest
# web
npm run format:check && npm run lint && npm run typecheck && npm test
```

## CI/CD

- **CI** (`.github/workflows/ci.yml`, GitHub Actions): one job per app (format, lint, types, build,
  unit + integration tests with coverage), a Docker build of every image, and coverage uploaded to
  **Coveralls** (parallel jobs with one flag per app). Enable the repo at coveralls.io; the
  workflow's `GITHUB_TOKEN` is enough for public repos.
- **Versioning** (`.github/workflows/release.yml`): [Conventional Commits](https://www.conventionalcommits.org)
  (`feat:`, `fix:`, `feat!:`) on `main` → release-please keeps a release PR per app with its
  CHANGELOG and SemVer bump. Merging it tags `<app>-vX.Y.Z`, creates the GitHub release and pushes
  `ghcr.io/<owner>/<repo>/<app>:X.Y.Z` and `:latest`.
- **Deployment**: target is Vercel (not configured yet). Every app also ships a Docker image
  (multi-stage, non-root, healthcheck) for any container host: set `DATABASE_URL`, `PORT`,
  `CORS_ORIGIN` on the API and `API_HOST_PORT` on the web.

## Configuration

| Variable        | App         | Example                                                                                |
| --------------- | ----------- | -------------------------------------------------------------------------------------- |
| `DATABASE_URL`  | APIs        | `postgres://app:app@localhost:5432/app` (FastAPI also accepts `postgresql+asyncpg://`) |
| `PORT`          | api-nest    | `3000`                                                                                 |
| `CORS_ORIGIN`   | APIs        | `http://localhost:4200`                                                                |
| `API_HOST_PORT` | web (nginx) | `api-nest:3000`                                                                        |
| `API_TARGET`    | web (dev)   | `http://localhost:3000`                                                                |
| `POSTGRES_*`    | compose     | `POSTGRES_USER=app` (root `.env`, read by docker compose)                              |

Each app (and the root, for docker compose) has a committed `.env.example` and a git-ignored `.env`:
`cp .env.example .env`. The APIs validate config at startup and fail fast if `DATABASE_URL` is
missing. Never commit real secrets.

## Adding a feature (checklist)

1. Domain: entity/rules + port changes, with unit tests first.
2. Application: one use case per action.
3. Infrastructure: ORM model + **migration** (`npm run migration:generate -- src/database/migrations/Name`
   / `uv run alembic revision --autogenerate -m "name"`) + repository adapter.
4. Presentation: DTO/schema with validation + endpoint + OpenAPI annotations.
5. Integration test for the endpoint; front: API adapter → store → components.
6. Commit with a Conventional Commit message.

## Decisions and trade-offs

- Angular 21, not 22: Angular 22 needs Node ≥ 24.15. Update with `ng update` once Node is upgraded.
- Offset pagination: simple and enough for the example. Switch to cursor pagination for large or
  fast-changing lists.
- Timestamps are set by the domain (injected `Clock`), not by the DB, so rules and tests are
  deterministic.
- npm lockfiles: if `npm ci` fails on Linux/CI with `Missing: … from lock file`, the lock was
  written on another OS without optional platform packages. Regenerate it from scratch
  (`rm -rf node_modules package-lock.json && npm install`).
- Migrations run on startup: right for one instance. With several replicas, run them as a separate
  release step.
