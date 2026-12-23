# Design Overview

The detailed design, data model and decision log live in the repository (`Design.md`, `Permissions.md`, `Development.md`) so they stay in step with the code. This page is the short version.

## Stack
- **Python / Flask** for nearly all logic, with server-rendered pages and a little JavaScript.
- **MySQL 8** for data, including recipe images.
- **Alembic** (Flask-Migrate) migrations, run automatically at container start.
- **WeasyPrint** for PDF.
- **Gunicorn** inside a single image; **docker-compose** runs web + MySQL.

## Data model (short)
- `users` – email, password hash, role (user/admin), status (pending/active/disabled).
- `nodes` – tree nodes (owner, parent, name, shared flag).
- `recipes` + `recipe_sections` – title, optional image, and ordered groups of ingredients and method.
- `recipe_placements` – which node a recipe appears in (a reference).
- `circle_members` – an owner's people, each with a global level (read or contribute).
- `comments` – recipe comments with author and time.

## Key rules
- Shared items are references to the original; no copies.
- One central permission module decides every access.
- Security: CSRF protection, login and registration rate limits, secure cookies and proxy support when HTTPS is enabled, images re-encoded.

See [Sharing and My People](Sharing-and-My-People) for the behaviour users see.
