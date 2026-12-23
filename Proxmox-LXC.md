# Proxmox LXC

ForkStack runs inside a Proxmox LXC container using the normal Docker setup.

1. Create a **Debian 12** (or Ubuntu LTS) container. Unprivileged is fine. 1 core, 1 GB RAM and 8 GB disk are plenty.
2. In the container's **Options → Features**, enable **Nesting** and **keyctl**. Start the container.
3. Inside the container, install Docker:
   ```
   curl -fsSL https://get.docker.com | sh
   ```
4. Follow [Installation](Installation).

## Tips
- Give the container a fixed IP or DHCP reservation so your reverse proxy can find it.
- Back up the whole container with Proxmox backups, plus a database dump (see [Backup and Restore](Backup-and-Restore)).
- Docker in LXC can have storage-driver or AppArmor issues on some setups. If you hit them, use a small VM instead; the steps are identical.
