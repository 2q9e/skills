---
name: harden-vps
description: Audit and harden a VPS from a Markdown briefing containing the connection steps. Inventories the OS, kernel, packages, services, containers and hosted web stack, verifies whether CVEs from the last 12 months (TLS/HTTPS, OpenSSH, web servers, runtimes, databases) are actually patched, reviews authentication, exposure, TLS and configuration weaknesses, then reports findings by severity and applies approved fixes. Use when asked to audit, review, secure, harden, patch or risk-assess a server or VPS, or to check that a server is up to date and safely configured.
---

<!-- Copyright (c) 2026 2q9e. See ../LICENSE for terms. -->
# Audit and harden a VPS

Work from evidence on the host, not from assumptions about it. Report only what commands actually returned, and keep "checked and clean" separate from "could not verify".

## Operating rules

**Authorization.** The briefing must identify the host. Confirm the user owns it or is authorized to assess it before connecting. Scope is that host and the services on it; do not scan, probe or log into anything else unless explicitly asked.

**Read-only first.** Finish the inventory and the review before changing anything. Never reach out to a second host from the first.

**No exploitation.** Do not run exploits, brute force, credential-stuff, fuzz or flood anything, even to "prove" a finding. Establish vulnerability from versions, configuration and advisories.

**Protect secrets.** Never copy private keys, tokens, password hashes or customer data off the host. Redact secrets in the report.

**Change control.** Never reboot, change SSH authentication, alter the firewall, or run a major version upgrade without explicit approval. Before each change: show the exact command, back up, apply, syntax-check, reload, verify, and record the rollback.

**Do not lock out.** Keep a second, already-authenticated session open for any SSH or firewall change, and confirm a fresh login works before closing the old one.

## Companion skills, if present

`better-research` and `better-subagent-use` may or may not exist in the current runtime.

- Check availability before starting. If a skill cannot be found, it is simply not there.
- **Never install, download, copy, enable or fetch** either skill. Their absence is normal and is not a blocker: proceed alone with the tools available.
- When `better-research` is present, use it for advisory and CVE lookup so claims are traced to primary sources, and follow its citation and provenance rules for the findings reported.
- When `better-subagent-use` is present, use it for orchestration: how to run independent read-only checks (OS and packages, web stack, authentication, exposure) in parallel, how to brief that work, and how to verify and integrate the results. It owns orchestration; this skill owns what to check and how to fix it.
- When neither is present, run the checks sequentially and say which lookups were unverified.

## 1. Read the briefing

Open the Markdown file the user supplied and extract the connection detail: host or IP, SSH port, user, key path, jump or bastion host, sudo method, and stated constraints such as a maintenance window, services that must not restart, or a change freeze. If something essential is missing, ask only for that.

Restate the plan in one short message: which host, what will be checked, that fixes come after the report, and any approval still needed.

## 2. Establish the session

Connect as documented, then confirm the intended machine before trusting anything else:

```sh
date -u; hostname -f; whoami; id
cat /etc/os-release; uname -a; uname -r
```

Record the provider instance ID or metadata where available. Note whether elevated privileges are needed and whether the briefing authorizes them.

## 3. Inventory the stack

Collect exact versions for:

- OS, distribution, release and support status (is it past end-of-life?)
- Kernel installed versus kernel running
- Package count, pending updates, held or pinned packages, reboot-required flag
- Running and enabled services, and what each one is for
- Listening sockets with owning process and bind address (loopback or public)
- Web tier: nginx, Apache, Caddy, Traefik, HAProxy; modules, vhosts, TLS certificates and expiry
- Application runtimes and frameworks actually deployed
- Databases and caches, their versions and exposure
- Containers, images, tags, restart policies, privileged flags, socket exposure
- Users with shells, administrative rights, recent logins
- SSH daemon effective configuration
- Firewall and NAT rules
- Scheduled jobs and timers
- Logging, retention and intrusion-prevention tooling
- Backup tooling and whether restores are tested

Command cookbook: [references/inventory-commands.md](references/inventory-commands.md).

## 4. Verify patch status for the last 12 months

"Current distro" is not a patch assessment. For every component found in step 3, establish the installed version, the version that fixes each advisory, and which of those are installed and actually running.

Prioritise these classes: the TLS and HTTPS stack (OpenSSL, GnuTLS, nginx, Apache, Caddy, HAProxy, HTTP/2 and HTTP/3 libraries, ACME clients), OpenSSH, privilege-escalation components, glibc, the kernel and netfilter, application runtimes, databases, container runtime (Docker, containerd, runc), VPN and mail servers, and WordPress with its plugins where present.

Status vocabulary per advisory: **patched**, **patched but service not restarted**, **vulnerable**, **unknown**, **not applicable**. A package upgraded without restarting the affected service stays in the second category, so say so.

Also flag: a distro past end-of-life (fixes will never arrive), held packages, container images older than their upstream fixes, and a newer kernel installed than the one running.

Method and sources: [references/cve-checks.md](references/cve-checks.md).

## 5. Review security beyond patching

Version data does not reveal an open root login, a world-readable `.env`, or a database listening on every interface. Check:

- **Authentication:** root login, password authentication, key strength and count, unrecognized authorized keys, users with empty passwords, MFA where available, passwordless administrative rules, exposed admin panels, default or vendor accounts still enabled
- **Exposure:** services bound to `0.0.0.0` that belong on loopback, databases and caches reachable from the internet, debug ports, unauthenticated metrics endpoints, directory listings
- **TLS:** protocol versions, cipher suites, certificate validity and auto-renewal, HTTP-to-HTTPS redirect, HSTS, weak or self-signed certificates in production
- **Web application:** default content, exposed `.git`, backups or `phpinfo`, outdated plugins, upload permissions, secrets inside the docroot
- **Filesystem and secrets:** permissions on `~/.ssh`, environment files and key material, world-writable files, secrets in shell history or world-readable logs
- **Abuse resistance:** fail2ban or equivalent, login rate limits, SSH exposed to the whole internet where a bastion would do
- **Detection and recovery:** brute-force patterns in auth logs, audit logging, log rotation, backups, encryption and restore testing
- **Containers:** privileged containers, Docker socket mounts, host networking, processes running as root, unpinned image tags

## 6. Report before changing anything

Present findings by severity, then ask what to fix. Each finding needs: severity, what is wrong, the evidence (the command and the decisive line of its output), why it matters, the fix, the risk of applying it, and whether it needs a restart, downtime or reboot.

Include what is already correct, and state what could not be verified and why. Never report a clean result you did not observe.

## 7. Fix, with approval

Apply in ascending order of risk: no-downtime configuration and permission fixes, then package updates, then service restarts, then kernel and reboot. Get approval per batch, and always separately for SSH authentication, firewall, reboot and major version upgrades.

Per change: preview the diff, back up, apply, syntax-check (`sshd -t`, `nginx -t`, `visudo -c`, `apachectl configtest`), reload rather than restart, re-verify, and note the rollback. Recipes: [references/remediation.md](references/remediation.md).

## 8. Verify and close

Re-run the exact checks that failed and show before and after. List every change made with its rollback. Report what is fixed, what was left alone because it needs a maintenance window or a decision, and what residual risk remains. Say plainly if a fix could not be verified.
