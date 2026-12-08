<!-- Copyright (c) 2026 2q9e. See ../../LICENSE for terms. -->

# Inventory command cookbook

Every command here is read-only. Run as the unprivileged user first; add elevated privileges only where noted and only when the briefing authorizes them. Distros differ: adapt the command and record what you actually ran.

## Identity and platform

```sh
date -u; hostname -f; whoami; id
cat /etc/os-release; uname -a; uname -r
free -h; df -h; nproc
```

Provider metadata (AWS; other clouds use different paths): `curl -s --max-time 5 http://169.254.169.254/latest/meta-data/instance-id`.

Support status: compare `VERSION_ID` with the vendor lifecycle page. Past end-of-life means no further security fixes.

## Packages and pending updates

```sh
# Debian / Ubuntu
apt list --upgradable 2>/dev/null
apt-mark showhold
[ -f /var/run/reboot-required ] && cat /var/run/reboot-required*
cat /etc/apt/apt.conf.d/20auto-upgrades 2>/dev/null

# RHEL family
dnf check-update; dnf versionlock list 2>/dev/null; needs-restarting -r

# Alpine
apk version -l '<'
```

Kernel drift: compare `uname -r` with the newest installed image (`dpkg -l 'linux-image*' | tail`, `rpm -q kernel | tail -3`).

## Services, sockets, exposure

```sh
systemctl list-units --type=service --state=running
systemctl list-unit-files --state=enabled
ss -tulpen
ss -tulpen | awk '$5 ~ /^0\.0\.0\.0|^\[::\]|^\*/ {print}'
```

The second command is the exposure shortlist: anything public that does not need to be.

## Web tier and TLS

```sh
nginx -v; nginx -T 2>/dev/null | head -120
apache2ctl -M; apache2ctl -S
openssl version -a
for f in /etc/letsencrypt/live/*/cert.pem; do openssl x509 -enddate -noout -in "$f"; done
command -v caddy haproxy traefik
ls /etc/nginx/sites-enabled /etc/apache2/sites-enabled 2>/dev/null
```

## Containers

```sh
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
docker images --format '{{.Repository}}:{{.Tag}} {{.CreatedSince}}'
docker inspect --format '{{.Name}} privileged={{.HostConfig.Privileged}} net={{.HostConfig.NetworkMode}}' $(docker ps -q) 2>/dev/null
ls -l /var/run/docker.sock
docker inspect --format '{{.Name}} {{range .Mounts}}{{.Source}}:{{.Destination}} {{end}}' $(docker ps -q) 2>/dev/null
```

## Databases and caches

```sh
psql --version; mysql --version; redis-server --version 2>/dev/null
ss -tlnp | grep -E '5432|3306|6379|27017|11211'
```

`requirepass` and `protected-mode` on Redis, and `listen_addresses` plus `pg_hba.conf` on PostgreSQL, decide whether a cache or database is reachable from the internet.

## Users, privileges, authentication

```sh
awk -F: '($3==0) || ($3>=1000 && $3<65534) {print $1, $3, $7}' /etc/passwd
awk -F: '$2=="" {print $1}' /etc/shadow   # requires root
getent group sudo wheel adm docker
ls -l /etc/sudoers.d/; visudo -c          # requires root for the full check
last -n 20; lastlog | tail -20
```

For a user's effective privileges: `sudo -l -U <user>`.

## SSH configuration

```sh
sshd -T | sort                            # requires root
ls -l /etc/ssh/sshd_config.d/
ss -tlnp | grep sshd
ls -l ~/.ssh; stat -c '%a %n' ~/.ssh ~/.ssh/authorized_keys 2>/dev/null
```

From `sshd -T` read: `permitrootlogin`, `passwordauthentication`, `kbdinteractiveauthentication`, `pubkeyauthentication`, `permitemptypasswords`, `maxauthtries`, `port`, `allowusers`, `x11forwarding`.

## Firewall

```sh
ufw status verbose        # requires root
iptables -S               # requires root
nft list ruleset | head -60
firewall-cmd --list-all
```

## Scheduling and persistence

```sh
crontab -l; ls -l /etc/cron.d /etc/cron.daily 2>/dev/null
systemctl list-timers --all
ls -l /etc/systemd/system/*.service 2>/dev/null
```

## Files, secrets, permissions

```sh
find / -xdev -type f -perm -0002 -ls 2>/dev/null | head -40
find /var/www /srv /opt -maxdepth 3 -name '.env*' -exec stat -c '%a %U %n' {} \; 2>/dev/null
grep -rl 'password' /var/log/* 2>/dev/null | head
```

## Logging, brute force, backups

```sh
journalctl --since '48 hours ago' -p err | tail -40
grep -c 'Failed password' /var/log/auth.log 2>/dev/null
systemctl status fail2ban sshguard 2>/dev/null
command -v restic borg duplicity rclone
```

## Hosted content and application runtimes

```sh
ls -la /var/www /srv /opt
php -v 2>/dev/null; node -v 2>/dev/null; python3 -V 2>/dev/null
command -v wp && wp --info
```
