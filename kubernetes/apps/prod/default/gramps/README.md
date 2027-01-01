# Gramps Web

Self-hosted genealogy research app. Gramps Web is the web frontend and REST API for [Gramps](https://gramps-project.org), storing family trees, media, and user accounts.

## Architecture

- `gramps` controller runs two containers using `ghcr.io/gramps-project/grampsweb:26.12.2`:
  - `app`: Gunicorn web server serving the API/frontend on port 5000.
  - `worker`: Celery worker for imports, exports, search indexing, and reports.
- `redis` controller runs Valkey as the Celery broker/result backend and rate-limit store.
- All Gramps state (user DB, Gramps tree DB, search index, caches, and media) is stored on a single 10Gi Rook-Ceph PVC named `gramps`, mounted into both containers via subPaths.
- Manual Gramps tree backups are stored on the NFS backup share `backup-nfs-gramps` (`/tank/backups/apps/gramps`) at `/mnt/backup` via `GRAMPSWEB_BACKUP_DIR`.
- `GRAMPSWEB_SECRET_KEY` is provided by the SOPS-encrypted `gramps-secret` (`app/secret.sops.yaml`).

## Configuration

- Internal access only via `gramps.${SECRET_DOMAIN}`.
- `GRAMPSWEB_TREE` is set to `Steffen` as the initial family tree name; Gramps Web creates it on first start if it does not exist.
- `GRAMPSWEB_BASE_URL` is set for correct links in e-mails/password resets.
- OIDC is configured against Keycloak (`https://iam.${SECRET_DOMAIN}/realms/${SECRET_DOMAIN}`). Add `GRAMPSWEB_OIDC_CLIENT_ID` and `GRAMPSWEB_OIDC_CLIENT_SECRET` to `gramps-secret` in `app/secret.sops.yaml`, and register `https://gramps.${SECRET_DOMAIN}/api/oidc/callback/custom` as a valid redirect URI in the Keycloak client.
- Keycloak client roles `owner`, `editor`, `member`, and `guest` are mapped via the default `groups` claim to Gramps Owner, Editor, Member, and Guest roles.
- Local username/password authentication remains enabled. Unmapped OIDC role claims fail closed and create/leave accounts disabled.
- `GRAMPSWEB_PROXY_FIX_X_FOR=1` because the app runs behind a single ingress-nginx proxy.
- Telemetry is disabled with `GRAMPSWEB_DISABLE_TELEMETRY=true`.
- On first start, open the app and use the first-run wizard to create the owner account and import a Gramps XML file.

## Dependencies

- Rook Ceph (for the persistent volume)
- NFS backup dataset `tank/backups/apps/gramps` on `192.168.0.51`: create it with owner `nfs:nfs` and mode `775` before reconciling, per [docs/BACKUPS.md](../../../../../docs/BACKUPS.md).

## Gotchas

- The Celery worker must run alongside the web server; long tasks such as large imports will fail or hang otherwise.
- The worker overrides only the image `args` (not `command`) so the image entrypoint still runs, loads `GRAMPSWEB_SECRET_KEY` from the environment, and runs user DB migrations.
- The upstream image runs as root and persists its Gramps database under `/root/.gramps/grampsdb`, so the PVC is mounted there rather than under `/app`.
- Valkey runs as UID/GID 999 with `fsGroup: 999`, bypassing its entrypoint's root-only `chown` step.
- The ingress allows uploads up to 10m for media imports.

## Backups

Gramps Web's built-in **Administration → Backups** feature is enabled with `GRAMPSWEB_BACKUP_DIR=/mnt/backup`. Tree owners can manually create, download, and restore backups from the UI; the newest 5 backups are kept on the NAS/NFS share `backup-nfs-gramps` (`/tank/backups/apps/gramps`).

Built-in backups include tree data, tree settings, and users, but **not media files**. Media on the `gramps` PVC must be backed up separately.

## References

- Project homepage: https://gramps-project.org/blog/
- Documentation: https://www.grampsweb.org/
- Gramps 6.0 manual: https://gramps-project.org/wiki/index.php/Gramps_6.0_Wiki_Manual
- Upstream: https://github.com/gramps-project/gramps-web-api
