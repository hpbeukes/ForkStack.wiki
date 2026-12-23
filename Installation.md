# Installation

ForkStack is supported via **Docker** only (web app + MySQL). The image is `ghcr.io/hpbeukes/forkstack`.

## Requirements
- A host with Docker and Docker Compose (Linux, Windows, macOS, or a [Proxmox LXC](Proxmox-LXC)).
- About 1 GB RAM and a few GB of disk.

## Steps
```
mkdir forkstack && cd forkstack
curl -O https://raw.githubusercontent.com/hpbeukes/ForkStack/main/docker-compose.yml
curl -o .env https://raw.githubusercontent.com/hpbeukes/ForkStack/main/.env.example
```
Edit `.env`:
- `SECRET_KEY` – a long random string. Generate one with `python -c "import secrets; print(secrets.token_hex(32))"`.
- `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` – choose strong passwords.
- `FORKSTACK_ADMIN_EMAIL`, `FORKSTACK_ADMIN_PASSWORD` – your first admin (password at least 10 characters).
- `FORKSTACK_PORT` – the port on the host (default `8473`).

Then start it:
```
docker compose up -d
```
Open `http://<host>:<FORKSTACK_PORT>` and log in with the admin account. See [First Login](First-Login).

The database tables are created automatically on first start. All settings are listed on [Configuration](Configuration).

## Pinning a version
Set `FORKSTACK_IMAGE=ghcr.io/hpbeukes/forkstack:1.0.0` in `.env` instead of following `latest`.

## Next
- Going on the internet? Read [HTTPS and Reverse Proxy](HTTPS-and-Reverse-Proxy).
- Set up [Backup and Restore](Backup-and-Restore).
