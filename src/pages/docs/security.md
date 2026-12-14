---
layout: ../../layouts/DocsLayout.astro
title: Security
description: How TinyKeel protects the panel, your credentials and your sites, and the limits you should know about.
---

## The model in one paragraph

The panel runs as **root**, because it installs packages and writes Nginx and systemd config. Everything that runs **your code** (deploy scripts, apps, workers, the scheduler, commands) runs as the unprivileged **`tinykeel`** user. TinyKeel is built so that code running as `tinykeel` can't reach root's secrets or trick root into reading or writing files for it.

## Signing in

- **First-run setup** needs a token that's only readable on the server, printed by the installer.
- **HTTPS from the start**: the panel's port uses a self-signed certificate until it has [a domain](/docs/panel), so your password never crosses the network in the clear. Check the fingerprint with `sudo tinykeel tls-fingerprint`.
- **Rate limiting**: logins, including the two-factor step, are limited per IP. Behind the panel's own proxy, the real client IP is trusted only when the request carries the proxy's secret header, so a site on the server can't fake its IP to get around the limit.
- **Sessions** are HttpOnly, SameSite cookies, marked Secure over HTTPS. They end after 12 hours without use and 30 days after login. Every form carries a CSRF token.

### Two-factor login

In **Settings → Login security**, turn on two-factor login:

1. Scan the QR code with an authenticator app (1Password, Bitwarden, Google Authenticator, Authy…), or type the key.
2. Enter the 6-digit code to confirm.
3. Save the **10 recovery codes** somewhere safe. Each works once, in place of a code.

Turning it on logs out every other session. **Log out other sessions** in the same card does that at any time.

Lost your phone and the recovery codes? On the server:

```bash
sudo tinykeel disable-2fa
```

## Credentials

| Secret | Where it lives | Who can read it |
|---|---|---|
| GitHub token, OAuth secret, S3 keys | `/var/lib/tinykeel/tinykeel.db` | root |
| Database and Redis passwords | TinyKeel's database, and each site's `.env` | root; the `tinykeel` user for `.env` |
| Backups | `/var/backups/tinykeel` | root |
| The panel's TLS key | `/var/lib/tinykeel/panel-tls.key` | root |

- **The GitHub token never reaches your sites.** Git runs as root, with the token in its environment only, in a cache root alone can read. Releases are unpacked by `tinykeel` from that cache.
- Passwords and keys are passed over stdin or the environment, never on a command line, so they don't appear in process lists or job logs.

## Isolation between root and sites

- **`.env` files** are loaded into apps by `tinykeel env-exec` running as the site user, not by systemd as root, so a `.env` linked to a root-only file just fails to open.
- **Site files** (SQLite databases, `laravel.log`) are read and written as `tinykeel` during backups, restores and on the Logs page. A symlink planted by a site can't make root read or overwrite anything else.
- **Database imports and restores** are loaded by an unprivileged user connected as the target database's own user, so a dump can't reach other databases or run commands as root.

## Limits to know about

- **All sites share the `tinykeel` user**, so one site can read another site's files and `.env`. Don't host apps you don't trust next to ones that matter. Use separate servers.
- **Redis is shared**. Sites use separate key prefixes, but a site with the Redis password can read any key.
- **The panel admin is powerful.** Anyone who can log in can deploy code, read `.env` files and restore databases. Use a strong password and two-factor login.
- **The firewall is off until you turn it on** (Security page, below). Databases, Redis and search engines listen on localhost either way.

## The Security page

> New in TinyKeel v0.4.9.

The **Security** page in the sidebar turns on three protections, each in one click. Its top row shows which are on.

### Firewall

Turns away every incoming connection except:

- **SSH**, on every port SSH listens on, plus 22, so you can't lock yourself out by turning it on;
- **HTTP and HTTPS** (80 and 443);
- **the panel's port** (8090). It stays open while the panel has no HTTPS domain, since that's how you reach it. Once it has one, you can close the port and use `https://<panel domain>` only;
- any **other ports** you list, such as `8080, 3000/udp, 6000:6100/tcp`.

It uses Ubuntu's `ufw`. TinyKeel's rules are marked `tinykeel` and replaced together when you save; rules you add yourself with `ufw` are kept. Many hosts also have a cloud firewall in their dashboard; it has to allow the same ports.

### Brute-force protection

Bans an address for an hour after 5 failed logins within 10 minutes, to SSH or to the panel, using `fail2ban` (jails `sshd` and `tinykeel-panel`). The page lists who is banned now and has **Unban** for each. If you lock yourself out, the ban ends after an hour, or lift it from another address. This comes on top of the panel's own limit (10 failed logins per address per 15 minutes) and two-factor login.

### Automatic security updates

Makes sure Ubuntu's `unattended-upgrades` installs security fixes every day: OpenSSL, the kernel, Nginx, PHP and the rest, without changing versions under your sites. Optionally, the server reboots at 04:00 (server time) when an update needs it; otherwise the page tells you when a reboot is waiting.

## Hardening checklist

- [ ] Panel on its own domain with HTTPS
- [ ] Two-factor login on, recovery codes saved
- [ ] Firewall, brute-force protection and automatic updates on (Security page)
- [ ] [Notifications](/docs/notifications) set up
- [ ] Off-site backups to a bucket with versioning
- [ ] SSH with keys only (`PasswordAuthentication no`)
- [ ] Untrusted apps on separate servers

## Reporting a vulnerability

Please report security issues privately through [GitHub's security advisories](https://github.com/abdielwilsn/tinykeel/security/advisories/new) rather than in a public issue.
