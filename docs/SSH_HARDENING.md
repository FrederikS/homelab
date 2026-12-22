# SSH Hardening

Goal: disable SSH password authentication so nodes only accept key-based logins.

K3s cluster nodes get this via `ansible/site.yml`: the `geerlingguy.security`
Ansible role plus a managed
`/etc/ssh/sshd_config.d/00-homelab-ssh-hardening.conf` drop-in (tagged
`ssh_hardening`) to override Ubuntu's cloud-init drop-in where present.

Proxmox VE nodes (`pve01`, `pve02`) use the separate `ansible/proxmox.yml`
playbook: the same `geerlingguy.security` role edits their
`/etc/ssh/sshd_config` directly, without creating a drop-in. Keeping the
Proxmox playbook separate leaves `site.yml` focused on the K3s cluster and
provides a place for Proxmox-specific roles later.

## K3s cluster nodes (test one host first)

```bash
cd ansible

ansible-galaxy role install -r roles/requirements.yml

# Only runs the Harden SSH role, only on the chosen host.
ansible-playbook site.yml --tags ssh_hardening --limit 192.168.0.106 --diff
```

Do not use `--check` for this role: check mode simulates the `fail2ban` package
installation without actually installing it, so the following "Ensure fail2ban
is running" task fails with `Could not find the requested service fail2ban`.
Run the play normally instead (it reports changes with `--diff`).

What the play does on the host:

- Installs and starts `fail2ban`, configured with the `sshd` jail using the
  `systemd` backend.
- Edits `/etc/ssh/sshd_config`: `PasswordAuthentication no`,
  `ChallengeResponseAuthentication no`, `PermitRootLogin prohibit-password`,
  `X11Forwarding no`, `UseDNS no`, `PermitEmptyPasswords no`,
  `GSSAPIAuthentication no`.
- Writes `/etc/ssh/sshd_config.d/00-homelab-ssh-hardening.conf` with
  `PasswordAuthentication no`, `KbdInteractiveAuthentication no`,
  `PermitRootLogin prohibit-password`, and `X11Forwarding no`. Because drop-ins
  are included before the main config and SSHD uses the first value found, this
  takes precedence over Ubuntu's cloud-init drop-in
  (`/etc/ssh/sshd_config.d/50-cloud-init.conf`), which can set
  `PasswordAuthentication yes`.
- Restarts `ssh` via handler.

Keep an existing SSH session open while testing. Verify before closing it:

```bash
# Effective config. Expect: passwordauthentication no,
# permitrootlogin without-password, kbdinteractiveauthentication no,
# x11forwarding no.
ssh ansible@192.168.0.106 'sudo sshd -T | grep -E "^(passwordauthentication|permitrootlogin|kbdinteractiveauthentication|x11forwarding) "'

# Password login must fail: "Permission denied (publickey)".
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password ansible@192.168.0.106

# fail2ban active for sshd.
ssh ansible@192.168.0.106 'systemctl status fail2ban --no-pager; sudo fail2ban-client status sshd'
```

Note: `sshd -T` prints `permitrootlogin without-password` for
`prohibit-password` (same setting). Verify `sshd -T` reports the expected
effective values — this catches any drop-in in `/etc/ssh/sshd_config.d/` that
sorts before `00-homelab-ssh-hardening.conf`.

### Verify all K3s nodes

From `ansible/`:

```bash
# Effective SSH config on every node. Expect: passwordauthentication no,
# permitrootlogin without-password, kbdinteractiveauthentication no,
# x11forwarding no.
ansible all -b -m ansible.builtin.shell \
  -a 'sshd -T | grep -E "^(passwordauthentication|permitrootlogin|kbdinteractiveauthentication|x11forwarding) "'

# Both services must be active on every node.
ansible all -b -m ansible.builtin.command \
  -a 'systemctl is-active ssh fail2ban'

# Every node must have the sshd jail running.
ansible all -b -m ansible.builtin.command \
  -a 'fail2ban-client status sshd'

# Ubuntu 24.04 hosts must run fail2ban 1.0.2-3ubuntu0.1 or newer.
ansible all -b -m ansible.builtin.command \
  -a 'dpkg-query -W fail2ban'
```

Quick rollback on a test host:

```bash
ansible-playbook site.yml --tags ssh_hardening --limit 192.168.0.106 \
  -e '{"security_ssh_password_authentication":"yes","security_ssh_challenge_response_auth":"yes","security_ssh_permit_root_login":"yes"}'
```

`fail2ban` stays installed unless removed with `apt remove fail2ban`.

## Proxmox VE nodes

`pve01` (`192.168.0.50`) and `pve02` (`192.168.0.51`) live in the separate
`ansible/inventory/proxmox/hosts.ini` inventory, not the homelab/K3s inventory.
`ansible/inventory/proxmox/group_vars/proxmox.yml` sets `ansible_user: root`
and the SSH hardening variables; root key-based SSH must already work on each
host. `ansible/proxmox.yml` installs and configures `fail2ban` with the `sshd`
jail as well.

Test one Proxmox host first with an existing SSH session and the Proxmox web UI
(`https://<pve-ip>:8006`) open as fallbacks:

```bash
cd ansible

ansible-galaxy role install -r roles/requirements.yml

# pve01 first
ansible-playbook -i inventory/proxmox/hosts.ini proxmox.yml \
  --tags ssh_hardening --limit 192.168.0.50 --diff

# After verifying pve01, apply to pve02
ansible-playbook -i inventory/proxmox/hosts.ini proxmox.yml \
  --tags ssh_hardening --limit 192.168.0.51 --diff
```

Verify pve01 from your workstation before applying to pve02 (keep an existing
session open):

```bash
ssh root@192.168.0.50 'sshd -T | grep -E "^(passwordauthentication|permitrootlogin|kbdinteractiveauthentication|x11forwarding) "; systemctl is-active ssh fail2ban; fail2ban-client status sshd'

# Must fail with "Permission denied (publickey)".
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password root@192.168.0.50
```

Check both Proxmox hosts via Ansible:

```bash
ansible proxmox -i inventory/proxmox/hosts.ini -b -m ansible.builtin.shell \
  -a 'sshd -T | grep -E "^(passwordauthentication|permitrootlogin|kbdinteractiveauthentication|x11forwarding) "; systemctl is-active ssh fail2ban; fail2ban-client status sshd; dpkg-query -W fail2ban'
```

Roll back on a test host:

```bash
ansible-playbook -i inventory/proxmox/hosts.ini proxmox.yml \
  --tags ssh_hardening --limit 192.168.0.50 \
  -e '{"security_ssh_password_authentication":"yes","security_ssh_challenge_response_auth":"yes","security_ssh_permit_root_login":"yes"}'
```

Proxmox VE is Debian-based and has no Ubuntu cloud-init drop-in, so
`ansible/proxmox.yml` relies on the `geerlingguy.security` role's direct edits
to `/etc/ssh/sshd_config` and does not create
`/etc/ssh/sshd_config.d/00-homelab-ssh-hardening.conf`. The Proxmox web UI uses
PAM on port 8006 and is not affected by `sshd_config` changes.

Caveat: both `pve-firewall` and `proxmox-firewall` services are active, but the
PVE firewall is currently disabled (`Status: disabled/running`, with an empty
nftables ruleset). Debian 13's `fail2ban` package defaults to its `nftables`
action. If the PVE firewall is enabled later, re-check SSH, LAN, and web UI
connectivity and verify `fail2ban-client status sshd`. If recovery is needed,
use the PVE web shell to restore the main `/etc/ssh/sshd_config` values before
restarting `ssh`, or use the manual fallback below.

## Ubuntu APT sources and fail2ban startup

On Ubuntu 24.04, `fail2ban` older than `1.0.2-3ubuntu0.1` fails to start under
Python 3.12 (`No module named 'asynchat'`). That fixed package comes from
`noble-updates`, so a node whose `/etc/apt/sources.list.d/ubuntu.sources` has
only `Suites: noble` and `noble-security` never receives it.

The `prereq` role (`ansible/roles/prereq/tasks/main.yml`) has a task tagged
`apt_sources` that ensures `noble-updates` and `noble-backports` are present on
all Ubuntu hosts and refreshes the APT cache when it changes:

```bash
ansible-playbook site.yml --tags apt_sources --diff
```

Check the configured suites on all Ubuntu hosts:

```bash
ansible all -b -m ansible.builtin.shell \
  -a 'grep -H "^Suites:" /etc/apt/sources.list.d/ubuntu.sources'
```

After refreshing the sources, upgrade `fail2ban` on nodes that already have the
old package installed and restart it:

```bash
ansible 192.168.0.101,192.168.0.103 -b -m ansible.builtin.apt \
  -a 'name=fail2ban state=latest'

ansible 192.168.0.101,192.168.0.103 -b -m ansible.builtin.service \
  -a 'name=fail2ban state=restarted enabled=true'
```

## Proxmox VE nodes (manual fallback)

Use these steps when hardening a Proxmox VE host manually — for example to
bootstrap root key access before Ansible can connect, if the playbook is
unavailable, or for emergency recovery. The automated path is
`ansible/proxmox.yml` above. Repeat the steps for each Proxmox node — SSH
configuration is not replicated across the cluster.

### 1. Ensure root has a working SSH key

From your workstation:

```bash
ssh-copy-id root@<pve-host>
ssh -o PasswordAuthentication=no root@<pve-host> true
```

The second command must succeed before you disable password authentication.
Keep the Proxmox web UI (`https://<pve-host>:8006`) and one existing SSH
session open as fallback. The PVE web UI uses PAM on port 8006 and is not
affected by `sshd_config` changes.

### 2. Check whether the drop-in directory is included

Proxmox VE 8/9 are based on Debian 12/13 and should include it:

```bash
grep -n 'Include.*sshd_config.d' /etc/ssh/sshd_config
```

### 3a. If an `Include` line is present

Create a drop-in file:

```bash
sudo tee /etc/ssh/sshd_config.d/00-homelab-ssh-hardening.conf >/dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
X11Forwarding no
EOF
```

The `00-` prefix makes it the first drop-in matched. SSHD uses the first
obtained value, so this overrides PVE's stock `PermitRootLogin yes` in the main
config and any cloud-init drop-in. `KbdInteractiveAuthentication` is the modern
option name, supported by OpenSSH 8.7+ (PVE 8 uses 9.x, PVE 9 uses 10.x).

### 3b. If no `Include` line is present

Edit `/etc/ssh/sshd_config` directly and set the options above (before any
`Match` block), replacing PVE defaults such as `PermitRootLogin yes` and
`#PasswordAuthentication yes`.

### 4. Validate the configuration

Run before restarting:

```bash
sshd -t && sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|x11forwarding) '
```

Expected output:

```text
passwordauthentication no
kbdinteractiveauthentication no
permitrootlogin without-password
x11forwarding no
```

### 5. Apply and verify

```bash
sudo systemctl restart ssh
```

From a new terminal on your workstation (keep the old session open):

```bash
ssh root@<pve-host> true
```

Key login must still work. Then confirm password authentication is rejected:

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password root@<pve-host>
```

This must fail with `Permission denied (publickey)`.

### 6. Optional: fail2ban parity with managed nodes

```bash
sudo apt-get update && sudo apt-get install -y fail2ban
sudo tee /etc/fail2ban/jail.local >/dev/null <<'EOF'
[sshd]
enabled = true
port    = 22
filter  = sshd
backend = systemd
EOF
sudo tee /etc/fail2ban/fail2ban.local >/dev/null <<'EOF'
[Definition]
logtarget = SYSTEMD-JOURNAL
EOF
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

Caveat: fail2ban adds nftables rules alongside Proxmox's own firewall. Verify
node and web UI connectivity after enabling it; skip fail2ban if you prefer to
rely on the PVE firewall.

### 7. Rollback

```bash
sudo rm /etc/ssh/sshd_config.d/00-homelab-ssh-hardening.conf   # or revert main config edits
sudo sshd -t && sudo systemctl restart ssh
```

If fail2ban was installed: `sudo systemctl disable --now fail2ban && sudo apt remove fail2ban`.
