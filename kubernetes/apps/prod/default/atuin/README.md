# Atuin

Self-hosted sync server for [Atuin](https://atuin.sh/), the shell history tool. Stores encrypted shell history, threads, and scripts, and syncs them between machines.

## Architecture

- `app/` runs `ghcr.io/atuinsh/atuin:18.29.0` with the `start` subcommand using the bjw-s app-template.
- Data is stored in a local SQLite database at `/config/atuin.db` on a 10Gi Rook-Ceph PVC named `atuin`.
- No external database or SOPS secret is required.
- `ks.yaml` defines the `atuin` Flux Kustomization, which depends on `rook-ceph-cluster` and includes the `app-backup-nfs` component.

## Configuration

- Internal ingress only (`className: internal`) at `atuin.${SECRET_DOMAIN}` on port 8888.
- Health endpoint: `/healthz` on port 8888.
- `ATUIN_OPEN_REGISTRATION: "false"` disables open registration. Create accounts with the server's `admin` CLI.
- Runs as non-root UID/GID 1000 with a read-only root filesystem. The PVC is mounted at `/config` (for `server.toml` and the SQLite database), and `/tmp` is `emptyDir`.
- Uses `strategy: Recreate` with a single replica to avoid two pods accessing the RWO SQLite volume during rollouts.
- `enableServiceLinks: false` avoids Kubernetes injecting an `ATUIN_PORT` service-link value.

### Creating an account

Registration is disabled. Create accounts from inside the Atuin pod:

```bash
kubectl exec -it -n default deploy/atuin -- atuin-server admin user create --email <email> <username>
```

The command prompts for a password, or reads the first line from stdin when not attached to a terminal.

### Client setup

Point the client at the server and log in:

```bash
atuin setup --only --sync https://atuin.${SECRET_DOMAIN}
atuin login -u <username> -p <password>
atuin sync
```

## Dependencies

- [Rook-Ceph](../../rook-ceph/) (`rook-ceph-cluster`) for the SQLite PVC.
- NFS backup dataset `tank/backups/apps/atuin` on `192.168.0.51`: create it with owner `nfs:nfs` and mode `775` before reconciling the app Kustomization, per [docs/BACKUPS.md](../../../../../docs/BACKUPS.md).
- Internal ingress (`nginx-internal`) and `k8s-gateway` DNS for `atuin.${SECRET_DOMAIN}`.

## Backups

A daily CronJob at 05:00 snapshots the SQLite database with `sqlite3 .backup` using the `alpine/sqlite` image, then archives it to `/mnt/backup` (`backup-nfs-atuin`, backed by `/tank/backups/apps/atuin`) as `export-<timestamp>.tar.gz`.

The backup pod is pinned to the same node as the Atuin pod with required pod affinity because the RWO PVC can only be shared by pods on the same node. The source PVC is mounted read-write in the backup pod so SQLite can access its WAL/SHM files during the online backup.

## Gotchas

- The backup `PersistentVolume` points at `/tank/backups/apps/atuin`; if that ZFS dataset does not exist, the backup pod will fail to mount its volume.
- The backup CronJob requires the Atuin pod to be running and scheduled on a node; otherwise the required pod affinity cannot be satisfied.
- Registration is disabled; create accounts with the `admin` CLI. If you temporarily enable `ATUIN_OPEN_REGISTRATION`, changes take effect on the next reconciliation/pod restart.
- Threads, history, and scripts sync through Atuin's encrypted record store. Command output capture is currently stored locally by Atuin and is not synced to the server.
- Do not expose this ingress externally; it is intended for LAN and Tailscale access only.

## Upstream documentation

- [Atuin GitHub](https://github.com/atuinsh/atuin)
- [Server setup](https://docs.atuin.sh/self-hosting/server-setup/)
- [Self-hosted usage](https://docs.atuin.sh/self-hosting/usage/)
- [Example server configuration](https://github.com/atuinsh/atuin/blob/main/crates/atuin-server/server.toml)
