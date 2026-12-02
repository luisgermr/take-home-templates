# Estado de Take-home Templates

Revisión: 2026-12-01 ([registro](../../../work-logs/2026-12/20261202T015038Z-claude-83406f68-7d2f-49be-b82c-3c86075e48c4.md))

## Situación
Templates base para take-home challenges (mentoría de Luis): `api-nest` (NestJS 12 + TypeORM 1 + PostgreSQL), `api-fastapi` (FastAPI + SQLAlchemy 2 async + Alembic, ruta AI engineer) y `web` (Angular 21, standalone + señales + OnPush). Mismo contrato HTTP en ambos backs; clean architecture, SOLID/DRY/YAGNI documentados en `README.md`. Repo Git local `main` en `70796a9`, sin remoto.

## Decisiones
- Luis: stack Node/NestJS/Angular/TypeORM/Postgres y Python/FastAPI; señales y standalone; SOLID, DRY, YAGNI; Coveralls y GitHub Actions; mantener Vitest (2026-12-01).
- Lead (reversibles): Angular 21 (22 exige Node ≥ 24.15; local 24.11); SQLAlchemy + Alembic como ORM Python; release-please para versionado; Render como destino de despliegue de ejemplo; README en inglés; Docker al final (Luis).

## Verificación (2026-12-01, local)
- api-nest: format, oxlint, tsc, build OK; 11 tests (7 unit + 4 integración Testcontainers); cobertura 95 % sentencias.
- api-fastapi: ruff, mypy strict OK; 18 tests (unit + integración Testcontainers con Alembic); cobertura 97 %.
- web: prettier, ESLint, tsc, build OK; 5 tests (store + página con HttpTestingController); cobertura 89 %.
- docker compose de punta a punta con ambos perfiles (nest y fastapi) OK antes de añadir cobertura en web.
- No ejecutado: CI de GitHub Actions, Coveralls, release-please, despliegue en Render.

## Pendiente
- Docker (al final, por Luis): la `package-lock.json` de `web` pierde dependencias opcionales de Linux al instalar desde Windows; `npm ci` falla en la imagen. Regenerar locks en un contenedor Linux.
- Publicar en GitHub (requiere autorización de Luis), reemplazar `OWNER/REPO` en los badges y activar el repo en coveralls.io (cuenta de Luis).
