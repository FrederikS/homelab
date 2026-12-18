# Keycloak

Identity and access management (OIDC/SAML) for the cluster. Backs SSO for internal
apps (e.g. tinyauth, rxresume). The ingress is `internal`, so Keycloak is reachable only
from the LAN and Tailscale (via `k8s-gateway`), not the public internet.

## Architecture

- Deployed with the official [keycloak-operator](https://www.keycloak.org/operator/installation)
  (`keycloak-operator` Kustomization), CRDs pinned via the upstream
  `keycloak-k8s-resources` URLs in `operator/kustomization.yaml`.
- The server itself is a `Keycloak` custom resource (`app/keycloak.yaml`), one instance.
- Database: external PostgreSQL from the CloudNativePG cluster `postgres-keycloak`
  (`db/cluster-keycloak.yaml`), not an embedded H2 store.
- TLS is terminated in front of Keycloak: HTTP is enabled in-cluster, the ingress is
  `ingressClassName: internal`, served by `nginx-internal`. `hostname.strict: true`
  pins the issuer to `https://iam.${SECRET_DOMAIN}/`, so the proxy must set
  `X-Forwarded-*` headers (`proxy.headers: xforwarded`).
- Pinned to `kubernetes.io/arch: amd64`; the image is not deployed on the ARM Pis.
- Backups: the daily `keycloak-backup` CronJob runs `kc.sh export` into the NFS backup
  PVC from the `app-backup-nfs` component. That exports realms/clients/users, not the
  Postgres data directory.

## Configuration notes

- `additionalOptions` maps to `KC_*` server options (see
  [all-config](https://www.keycloak.org/server/all-config)). JVM flags do **not**
  belong there — use `env` with `JAVA_OPTS_APPEND`.
- No prebuilt optimized image is used, so each pod start detects configuration
  changes and runs the Quarkus augmentation at boot (~15s "Updating the server
  image" in the logs) before the server starts.
- The backup CronJob shells into the `keycloak` container with a dedicated
  ServiceAccount that only has `pods`/`pods/exec` in the `auth` namespace.

## Gotchas

### CVE-2026-114938 ("Java4Shell")

The bundled JDK (Keycloak 26.x runs on Java 21) is in the affected version range
(OpenJDK >= 17.0.6) for the Base64 intrinsic out-of-bounds write. Exploitation
additionally requires an x86-64 CPU exposing `avx512f`, `avx512bw`, `avx512vbmi`
and `bmi2`; HotSpot only selects the vulnerable intrinsic when all are present.

`nas01` exposes only `bmi2` (verified 2026-11-18), so the bug is not reachable
here, and the ARM nodes are immune. As a belt-and-braces measure `keycloak.yaml`
sets:

```yaml
env:
  - name: JAVA_OPTS_APPEND
    value: "-XX:-UseBASE64Intrinsics"
```

Verify it took effect. `java -XX:+PrintFlagsFinal -version` inside the container does
**not** show it - `JAVA_OPTS_APPEND` is only read by `kc.sh`, so a fresh `java`
invocation still reports the default. Inspect the running server process instead:

```bash
# the actual command line of PID 1
kubectl exec -n auth keycloak-0 -- sh -c 'tr "\0" " " < /proc/1/cmdline'
# the flag as the live JVM reports it - expecting: -XX:-UseBASE64Intrinsics
kubectl exec -n auth keycloak-0 -- sh -c 'jcmd 1 VM.flags | tr " " "\n" | grep -i base64'
```

Note that `nas01` has no AVX-512 VBMI, so the advisory's PoC prints
`NOT REPRODUCED` here with or without the flag - a passing PoC run proves nothing
on this hardware. The flag check above is the real verification.

Remove the flag once the Keycloak tag in `operator/deploy.yaml` is built on a
patched JDK (advisory: https://openjdk.org/groups/vulnerability/advisories/2026-11-17).
Re-check the CPU flags before removing it — if Keycloak ever lands on AVX-512
hardware, the flag is what keeps it safe.

## References

- Docs: https://www.keycloak.org/documentation
- Operator: https://www.keycloak.org/operator/installation
- Upgrading: https://www.keycloak.org/docs/latest/upgrading/index.html
