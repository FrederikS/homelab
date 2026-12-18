# immich-drop

A tiny, zero-login web app for collecting photos/videos from anyone into your Immich server.

## Description

immich-drop allows admin users to create public invite links for uploading photos/videos directly to your Immich server. Invite links are public-by-URL and can be configured with passwords, album assignment, and expiry dates.

The app runs with `replicas: 0` by default. It is exposed internally through `nginx-internal` at `drop.${SECRET_DOMAIN}`, and a Tailscale sidecar provides an **on-demand public Funnel URL** only while the pod is running. When scaled to 0 there is no public endpoint and no Tailscale node.

Recipients do **not** need Tailscale. The Funnel URL is reachable from the public internet; Tailscale is only the transport between Tailscale's Funnel relay and the sidecar inside the pod. Tailscale access is only needed for the internal `drop.${SECRET_DOMAIN}` URL.

## Dependencies

- [immich](../immich/) - Required: Immich server must be running
- Tailscale tailnet with MagicDNS, HTTPS certificates, and Funnel enabled
- ACL tag/permission allowing Funnel for this sidecar (see below)

## Configuration

### Required Secrets

The SOPS secret `immich-drop-secret` needs:

| Key              | Description                                                                                                                |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `IMMICH_API_KEY` | Immich API key with asset.upload permissions (and album.create, album.read, albumAsset.create if album support is enabled) |
| `TS_AUTHKEY`     | Ephemeral Tailscale auth key tagged `tag:immich-drop`                                                                      |

Generate a **reusable, ephemeral** auth key in the Tailscale admin console with the `tag:immich-drop` tag, then add it to the SOPS secret:

```bash
sops kubernetes/apps/prod/default/immich/drop/secret.sops.yaml
```

Add these to the tailnet ACL policy (and enable Funnel under the admin console Access Controls page):

```json
"tagOwners": {
  "tag:immich-drop": ["autogroup:admin"]
},
"nodeAttrs": [
  {
    "target": ["tag:immich-drop"],
    "attr": ["funnel"]
  }
]
```

`autogroup:admin` only controls who may assign the `tag:immich-drop` tag; it does not grant the sidecar access to your tailnet. Funnel needs the tagged node to have the `funnel` node attribute, but no tailnet access grants. Check your existing ACL/grants: a broad rule with `src: ["*"]` includes tagged devices, so prefer explicit users, groups, or `autogroup:member` where possible. Once access is allow-list based, a tagged device with no matching grant has no tailnet access; a policy test can assert this if desired.

Note: `SESSION_SECRET` is auto-generated if not provided.

### Environment Variables

| Variable                     | Default                         | Description                                     |
| ---------------------------- | ------------------------------- | ----------------------------------------------- |
| `IMMICH_BASE_URL`            | `http://immich-server:2283/api` | Immich API base URL                             |
| `IMMICH_API_KEY`             | (secret)                        | API key for Immich                              |
| `PUBLIC_UPLOAD_PAGE_ENABLED` | `false`                         | Enable public upload page (disabled by default) |
| `IMMICH_ALBUM_NAME`          | (not set)                       | Album name to auto-assign uploads to            |
| `SESSION_SECRET`             | (secret)                        | Session encryption secret                       |
| `CHUNKED_UPLOADS_ENABLED`    | `false`                         | Enable chunked uploads for large files          |
| `CHUNK_SIZE_MB`              | `95`                            | Chunk size in MB                                |
| `FORWARDED_ALLOW_IPS`        | (set to `*`)                    | Trust nginx/Tailscale `X-Forwarded-Proto`       |

`PUBLIC_BASE_URL` is intentionally unset: invite links are generated from the request URL, so links created via the Funnel URL use the public `*.ts.net` hostname and links created via the internal URL stay internal.

### Tailscale Funnel sidecar

The pod includes a `ghcr.io/tailscale/tailscale` sidecar configured via `funnel-config.yaml`:

- Runs in userspace networking mode as non-root with read-only root and all capabilities dropped.
- Stores state under `/var/lib/tailscale/state` in an `emptyDir` and uses an ephemeral auth key, so scaling to 0 removes the node. The subdirectory is required because the non-root sidecar needs to own and `chmod` its state directory.
- Serves `http://127.0.0.1:8080` over HTTPS on port 443 with `AllowFunnel` enabled.
- Uses `${TS_CERT_DOMAIN}` in the serve config; Flux escapes it as `$${TS_CERT_DOMAIN}` in source and containerboot substitutes `<hostname>.<tailnet>.ts.net` at startup. This is a runtime placeholder derived from the tailnet's HTTPS/MagicDNS domain, not a repo variable or Secret.
- Public URL: `https://immich-drop.<tailnet-name>.ts.net`.

## Usage

**When needed:**

1. Scale up the app (starts both immich-drop and the Funnel sidecar):
   ```bash
   kubectl scale deployment immich-drop -n default --replicas=1
   ```
2. Wait for the pod to be ready, then open `https://immich-drop.<tailnet-name>.ts.net` (or the internal `drop.${SECRET_DOMAIN}` URL on LAN/Tailscale).
3. Create invite links from the **Funnel URL** if the recipient is outside your tailnet/LAN, otherwise the absolute invite URL will use the internal hostname.
4. Optionally enable password login on Immich if required for the invite flow.

**After use:**

1. Scale down the app (removes the pod and public Funnel endpoint):
   ```bash
   kubectl scale deployment immich-drop -n default --replicas=0
   ```
2. Verify the endpoint no longer responds and the ephemeral node disappears from the Tailscale machines list.
3. Disable password login on Immich if it was enabled.

> `replicas: 0` is the Git-desired state; a later HelmRelease/Flux reconcile may return a manually scaled Deployment to 0. Scale up close to when sharing is needed.

## Gotchas

- Funnel does not support custom domains; it only publishes `*.ts.net`. There is no per-node Funnel toggle in the Tailscale admin console — the route is active whenever the pod is running and disappears when it scales to 0.
- While the pod is running, anyone with the Funnel URL can reach the app; access control is the invite-link/password model itself. Recipients do not join your tailnet. Treat the Funnel URL as public.
- `FORWARDED_ALLOW_IPS: "*"` trusts forwarded headers from any peer that can reach the pod. This is acceptable only while the app is reachable via the internal ingress or loopback sidecar; narrow it to the cluster pod CIDR if direct pod access is ever possible.
- Funnel bandwidth is subject to Tailscale relay limits; large uploads may be slower than LAN/Tailscale access.
- The sidecar public hostname is derived from `TS_HOSTNAME` and the tailnet name; changing it means changing `TS_HOSTNAME` in `release.yaml`.

## Upstream Documentation

- GitHub: https://github.com/Nasogaa/immich-drop
- Docker Image: `ghcr.io/nasogaa/immich-drop`
