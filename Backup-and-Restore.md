# Backup and Restore

All data, including recipe images, is in the MySQL database (Docker volume `forkstack_db`). A database dump is a complete backup.

## Backup
From the folder with your `docker-compose.yml`:
```
docker compose exec db sh -c 'mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" forkstack' > backup.sql
```
Schedule it (cron, Task Scheduler) and copy the file somewhere else. Keep your `.env` backed up too, especially `SECRET_KEY` and the passwords.

## Restore
On a fresh or existing install with the stack running:
```
docker compose exec -T db sh -c 'mysql -u root -p"$MYSQL_ROOT_PASSWORD" forkstack' < backup.sql
```
Then `docker compose restart web`.

## Proxmox
Also use Proxmox backups of the container or VM for whole-machine recovery.

Test a restore occasionally; an untested backup is not a backup.
