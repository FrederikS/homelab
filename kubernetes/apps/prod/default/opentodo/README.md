# OpenTodo

Self-hosted task manager (SQLite-backed) with a web app, mobile apps, CalDAV,
and optional OpenID Connect single sign-on.

## Architecture

- Deployed with the [bjw-s app-template](https://github.com/bjw-s-labs/helm-charts)
  (`5.3.0`) as a single container running
  `ghcr.io/opentodoapp/opentodo:1.36.0`.
- SQLite database, attachments, and server secrets live on a 5Gi Rook-Ceph PVC
  (`opentodo`) mounted at `/data`.
- `ks.yaml` depends on `rook-ceph-cluster` and includes the `app-backup-nfs`
  component.
- Runs as non-root UID/GID `65532` with a read-only root filesystem, an
  `emptyDir` on `/tmp`, and a single replica using `strategy: Recreate` because
  SQLite has one writer. The pod joins supplemental group `100` (`nfs`) so it
  can write to the `nfs:nfs 775` backup dataset.
- The NFS backup share `backup-nfs-opentodo` is mounted at `/backups` for
  OpenTodo's built-in scheduled backups.
- `opentodo-secret` (SOPS-encrypted, see `app/secret.sops.yaml.tmpl`) provides
  `OPENTODO_OIDC_CLIENT_ID` and `OPENTODO_OIDC_CLIENT_SECRET`.

## Configuration

- Internal access only at `https://opentodo.${SECRET_DOMAIN}` via
  `ingressClassName: internal`; `OPENTODO_BASE_URL` is set to the same address.
- Health endpoint: `/healthz` on port 8080.
- `OPENTODO_ALLOW_SIGNUP=false` keeps open sign-up closed.
- `OPENTODO_SETUP_CODE=required` makes the first-run setup screen ask for a
  one-time setup code printed in the pod logs until the owner account exists.
- `nginx.ingress.kubernetes.io/proxy-body-size: 64m` allows attachment uploads
  above nginx's 1m default (OpenTodo defaults to 25 MiB per file). Raise it if
  browser-based backup-restore uploads larger than 64m are needed; restoring
  from the `/backups` NFS destination does not go through this limit.
- Optional feature presets (`OPENTODO_MCP`, `OPENTODO_CALDAV`,
  `OPENTODO_CALENDAR_FEEDS`, outgoing SMTP, etc.) are left unset/default off.
  Add them under `controllers.opentodo.containers.app.env` if needed.

### First visit and owner account

After the pod is running, read the one-time setup code from its logs:

```bash
kubectl logs -n default deploy/opentodo
```

Open `https://opentodo.${SECRET_DOMAIN}`, enter the setup code, and create the
owner account with a password. The owner account always keeps password
break-glass access; `https://opentodo.${SECRET_DOMAIN}/?owner=1` shows the
password form while SSO-only mode is active.

### Single sign-on (Keycloak)

SSO is configured through environment variables (which lock the corresponding
fields in the UI):

- Issuer: `https://iam.${SECRET_DOMAIN}/realms/${SECRET_DOMAIN}`
- Display name: `Keycloak`
- Scopes: `openid email profile`
- `OPENTODO_OIDC_SSO_ONLY=true`: password/passkey sign-in is disabled for
  everyone except the owner; members see only the Keycloak button.
- `OPENTODO_OIDC_ALLOW_PROVISION=true`: a new `member` account is created on
  first SSO sign-in.

Create a Keycloak client (confidential, authorization code + PKCE, scopes
`openid email profile`) with redirect URI:

```text
https://opentodo.${SECRET_DOMAIN}/api/v1/auth/oidc/callback
```

Ensure Keycloak includes `email` and `email_verified` claims and that users'
email addresses are marked verified, otherwise new accounts cannot be
provisioned or linked. Then create the secret from the template and encrypt it:

```bash
cp kubernetes/apps/prod/default/opentodo/app/secret.sops.yaml.tmpl \
  kubernetes/apps/prod/default/opentodo/app/secret.sops.yaml
# edit secret.sops.yaml with the Keycloak client ID and secret
sops --encrypt --in-place kubernetes/apps/prod/default/opentodo/app/secret.sops.yaml
```

The owner is never linked to an SSO identity by email alone. After signing in
with the owner password, link Keycloak in **Settings → Account → Security →
Linked accounts**.

## Backups

OpenTodo's built-in backup feature is seeded on first start (when no backup
settings exist yet) via environment presets:

- Destination: local folder `/backups` (the `backup-nfs-opentodo` NFS share)
- Schedule: daily at `03:00` server time (`TZ=${TIMEZONE}`)
- Retention: keep the newest 7 archives
- Compression: enabled; no backup passphrase set

Archives are transactionally consistent snapshots of the SQLite database,
`push_vapid.pem`, and attachments. They exclude `/data/secrets/` (OIDC client
secret, backup destination credentials, and any backup passphrase). Restore from
**Settings → Server → Backups** or with `opentodo restore` while the server is
stopped.

The backup environment variables only seed the settings on the first start;
later changes in the web UI take precedence.

## Dependencies

- [Rook-Ceph](../../rook-ceph/) (`rook-ceph-cluster`) for the `/data` PVC.
- NFS backup dataset `tank/backups/apps/opentodo` on `192.168.0.51`, created
  per [docs/BACKUPS.md](../../../../../docs/BACKUPS.md):

  ```bash
  zfs create tank/backups/apps/opentodo
  chown nfs:nfs /tank/backups/apps/opentodo
  chmod 775 /tank/backups/apps/opentodo
  ```

  Create a snapshot after the `chown`/`chmod` so replication to `pond` carries
  the correct ownership. The pod's supplemental group `100` matches the `nfs`
  group GID on the NAS; update it if that GID differs.

- Keycloak (`iam.${SECRET_DOMAIN}`) for SSO.
- Internal ingress (`nginx-internal`) and `k8s-gateway` DNS.

## Gotchas

- Do not scale the Deployment; OpenTodo uses SQLite with a single writer and
  upgrades use `Recreate`.
- Migrations run on startup and have no down-migrations. Take a backup before
  upgrading.
- The container image is distroless (no shell, `kubectl exec`/`cp` do not
  work).
- If the NFS backup dataset is not `nfs:nfs 775` or the NAS `nfs` group GID no
  longer matches `supplementalGroups: [100]`, scheduled backups fail with a
  permission error.
- The OIDC client secret is stored under `/data/secrets/oidc.json` (or supplied
  via env vars here) and is not included in backup archives; the deployment
  supplies it from `opentodo-secret`, so it is available after restore without
  re-entering it.

## References

- Docs: https://open-todo.app/docs/self-hosting/kubernetes/
- SSO: https://open-todo.app/docs/self-hosting/sso/
- Configuration: https://open-todo.app/docs/self-hosting/configuration/
- Backups: https://open-todo.app/docs/backups/
- GitHub: https://github.com/OpenTodoApp/OpenTodo
