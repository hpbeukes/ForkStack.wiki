# Contributing

Issues and pull requests are welcome. Keep changes small and focused, and in keeping with the aim: simple, not over-complicated.

## Local setup (Windows shown)
```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python -m pytest -q tests
```
Tests use SQLite and need no Docker.

## Run the full stack from source
```
copy .env.example .env
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build
.venv\Scripts\python tests\smoke_docker.py http://localhost:8473
```
Stop and clean up with `docker compose down -v`.

## Code layout
- `app/models.py` – database models.
- `app/permissions.py` – all access rules. Never add permission logic to templates.
- `app/blueprints/` – routes (`auth`, `main`, `recipes`, `admin`).
- `app/services.py` – image processing, section parsing, node deletion.
- `app/templates/`, `app/static/` – UI.
- `migrations/versions/` – Alembic migrations.

## Changing the database
Change `app/models.py`, then generate a migration against a database already at head:
```
flask db migrate -m "describe change"
```
Review the file and commit it. MySQL refuses to drop an index that a foreign key needs, so when dropping a table, drop just the table.

## Pull requests
- Add or update tests for behaviour you change.
- Update the relevant docs (`Design.md`, `Permissions.md`) when behaviour changes.
- Releases are made by pushing a `v*` tag, which publishes the image to GHCR.
