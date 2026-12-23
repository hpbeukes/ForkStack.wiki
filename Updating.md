# Updating

```
docker compose pull
docker compose up -d
```
Database migrations run automatically when the web container starts, so there is nothing else to do.

## Before you update
- Take a backup ([Backup and Restore](Backup-and-Restore)).
- Read the [Changelog](Changelog) for anything that needs attention.

## Pinning and rolling back
- To stay on a version, set `FORKSTACK_IMAGE=ghcr.io/hpbeukes/forkstack:<version>` in `.env`.
- To roll back, set the older version, but note that a migration may already have changed the database. Restore the backup taken before updating if the older version does not start.
