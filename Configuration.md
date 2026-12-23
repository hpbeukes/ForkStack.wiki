# Configuration

All settings are environment variables in `.env`, read by `docker-compose.yml`. After changing `.env`, run `docker compose up -d`.

| Variable | Purpose | Default |
|---|---|---|
| `FORKSTACK_PORT` | Host port for the website | `8473` |
| `SECRET_KEY` | Signs login sessions. **Required.** Keep it secret and stable | – |
| `MYSQL_DATABASE` | Database name | `forkstack` |
| `MYSQL_USER` | Database user | `forkstack` |
| `MYSQL_PASSWORD` | Database user password. **Required** | – |
| `MYSQL_ROOT_PASSWORD` | Database root password. **Required** | – |
| `FORKSTACK_HTTPS` | `true` when behind an HTTPS proxy (secure cookies, trusts proxy headers) | `false` |
| `FORKSTACK_MAX_IMAGE_MB` | Max image upload size in MB (images are also resized to 1600 px) | `5` |
| `FORKSTACK_ADMIN_EMAIL` | First admin email, created on first start | – |
| `FORKSTACK_ADMIN_PASSWORD` | First admin password (at least 10 characters) | – |
| `FORKSTACK_IMAGE` | Docker image to use, e.g. a pinned version | `ghcr.io/hpbeukes/forkstack:latest` |

Notes:
- Changing `SECRET_KEY` logs everyone out.
- Changing the database passwords after first start requires also changing them inside MySQL; set them correctly before the first start.
- Data lives in the Docker volume `forkstack_db`.
