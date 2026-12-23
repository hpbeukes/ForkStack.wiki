# HTTPS and Reverse Proxy

If anyone reaches ForkStack over the internet, put it behind a reverse proxy that provides HTTPS.

## 1. Set the HTTPS flag
In `.env`:
```
FORKSTACK_HTTPS=true
```
This turns on secure cookies and makes ForkStack trust the `X-Forwarded-*` headers from the proxy. Without HTTPS, leave it `false` or login cookies will not work.

Restart: `docker compose up -d`.

## 2. Point the proxy at the web port
The proxy forwards to `http://<host>:<FORKSTACK_PORT>`.

**Caddy** (automatic certificates):
```
recipes.example.com {
    reverse_proxy 127.0.0.1:8473
}
```

**Nginx Proxy Manager:** add a Proxy Host, scheme `http`, forward host and port to ForkStack, tick *Websockets support* off (not needed), and request a Let's Encrypt certificate with *Force SSL*.

**Traefik (labels sketch):** route your hostname to service port `8000` of the `web` container.

## 3. Lock it down
- If the proxy runs on the same host, bind the port to localhost only: change the `ports` line in `docker-compose.yml` to `"127.0.0.1:${FORKSTACK_PORT:-8473}:8000"`.
- Never publish the MySQL port. The compose file does not, so keep it that way.
- Change every default password in `.env` before first start.
- Login is rate limited (10 per minute per IP) and registration (10 per hour per IP). New accounts need admin approval.
