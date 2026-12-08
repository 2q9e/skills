<!-- Copyright (c) 2026 2q9e. See ../../LICENSE for terms. -->

# Remediation recipes

Apply in ascending order of risk. No-downtime configuration fixes first, then package updates, then service restarts, then kernel and reboot.

For every change: preview the diff, back up, apply, syntax-check, reload rather than restart, re-verify, record the rollback.

```sh
cp -a file file.bak-$(date +%F)
```

Syntax checks: `sshd -t`, `nginx -t`, `apachectl configtest`, `visudo -c`, `nft -c -f file`, `caddy validate`.

## Package updates

```sh
# Debian / Ubuntu: preview, then apply non-kernel packages
apt-get -s upgrade | head -60
apt-get install --only-upgrade <packages>
[ -f /var/run/reboot-required ] && echo reboot-required

# Find services still running old libraries
command -v needrestart && needrestart -r l

# RHEL family
dnf update --security
needs-restarting -r
```

Enable automatic security updates where appropriate: `dpkg-reconfigure -plow unattended-upgrades`, or `dnf-automatic` limited to security advisories. Schedule a reboot window rather than rebooting during discovery.

## SSH hardening (highest lockout risk)

Preconditions: key authentication verified in a second session, correct user, working privilege escalation.

```sh
# /etc/ssh/sshd_config.d/99-hardening.conf
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2

sshd -t && systemctl reload ssh
```

Verify a new session before closing the old one. Rollback: remove the drop-in file and reload. Never disable the last working authentication method.

## Brute-force resistance

```sh
apt-get install fail2ban
# /etc/fail2ban/jail.d/sshd.local -> [sshd] enabled = true
systemctl enable --now fail2ban
fail2ban-client status sshd
```

## Firewall

```sh
ufw allow <ssh-port>/tcp      # before enabling, always
ufw default deny incoming
ufw default allow outgoing
ufw enable
ufw status verbose
```

Never flush rules or disable the firewall over a remote session.

## TLS and HTTPS

```sh
certbot renew --dry-run
openssl s_client -connect 127.0.0.1:443 -servername <host> -tls1_1 </dev/null 2>&1 | head -5
```

Require TLS 1.2 or newer, strong cipher suites, an HTTP-to-HTTPS redirect, HSTS at the edge, and automatic renewal with a working dry run. Reload the proxy after configuration changes.

## Exposure and data services

Bind databases and caches to loopback, or restrict the firewall to known source addresses. Disable services that are not used. Remove default, demo and vendor accounts. Close public admin panels and debug endpoints.

## Filesystem and secrets

```sh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys ~/.ssh/id_* /path/to/.env
chmod 640 /etc/app/secrets.conf
```

Never use world-writable modes. Ownership matters as much as mode: secrets belong to a service account, not every user.

## Containers

Remove privileged mode, drop capabilities that are not needed, avoid mounting the Docker socket into a container, pin images by digest, rebuild images whose base has received fixes, and run application processes as non-root.

## Detection and recovery

Persist the journal (`Storage=persistent` in `journald.conf`), enable auditd where audit requirements exist, verify log rotation, review auth logs for brute-force patterns, and confirm backups exist, are encrypted, and have been restored at least once.
