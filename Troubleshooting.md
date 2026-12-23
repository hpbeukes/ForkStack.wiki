# Troubleshooting

First look at the logs: `docker compose logs web` and `docker compose logs db`.

| Problem | Cause and fix |
|---|---|
| `docker compose up` says a variable is not set | `SECRET_KEY`, `MYSQL_PASSWORD` or `MYSQL_ROOT_PASSWORD` is missing in `.env`. |
| Web logs show "Connection refused" for `db` at start | Normal for the first seconds while MySQL starts; the web container retries. If it never stops, check the `db` logs and that the DB passwords match the first start. |
| "Access denied" for the database | The passwords in `.env` differ from what MySQL was first created with. Restore the original values, or remove the volume (`docker compose down -v`, **deletes all data**) on a new install. |
| Cannot log in with a new account | The account is pending. An admin must approve it under **Users**. |
| Forgot password | An admin sets a new one on **Users**. There is no email reset. |
| Login works over HTTP but not behind the proxy (or loops back to login) | Set `FORKSTACK_HTTPS=true` when using HTTPS; leave it `false` for plain HTTP. |
| Too many login attempts | Login is limited to 10 per minute per IP. Wait a minute. |
| Image upload rejected | Over `FORKSTACK_MAX_IMAGE_MB` (5 by default) or not a valid image. |
| Port already in use | Change `FORKSTACK_PORT` in `.env` and run `docker compose up -d`. |
| Docker fails inside Proxmox LXC | Enable **Nesting** and **keyctl**, or use a VM. See [Proxmox LXC](Proxmox-LXC). |
| Someone cannot see what I shared | Check they are on **My people**, have an approved account, and that the node or recipe shows as shared. |
| Cannot pull the image (unauthorised) | The GHCR package must be set to **Public** by the maintainer. |

Still stuck? Open an issue in the repository with the relevant log lines (remove passwords).
