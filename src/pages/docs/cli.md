---
layout: ../../layouts/DocsLayout.astro
title: Command line
description: The tinykeel command on the server, for recovery and the few things that don't belong in the browser.
---

Run these on the server as root (with `sudo`). The panel's service runs `tinykeel serve`; the other commands work while it's running.

## Recovery

| Command | What it does |
|---|---|
| `tinykeel reset-admin` | Removes the admin account and prints a new `/setup?token=…` link to create one. Use it if you forget your password. No restart needed. |
| `tinykeel disable-2fa` | Turns off two-factor login for the admin. Use it if you've lost your phone and your recovery codes. |
| `tinykeel reset-panel-domain` | Stops redirecting the panel to its domain, so it answers on `https://IP:8090` again. Use it if the panel's domain stops working. |
| `tinykeel tls-fingerprint` | Prints the SHA-256 fingerprint of the panel's self-signed certificate, to check against your browser's warning. |

## Information

| Command | What it does |
|---|---|
| `tinykeel version` | Prints the installed version. |
| `tinykeel help` | Lists the commands. |

## Internal

| Command | What it does |
|---|---|
| `tinykeel env-exec FILE CMD…` | Runs `CMD` with the variables in `FILE` (a `.env`). App services use it, as the site user, so the file is read with that user's permissions. |

## `tinykeel serve`

The panel itself. The installer sets up its service, so you rarely run this by hand.

| Flag | Environment | Default | What it does |
|---|---|---|---|
| `--addr` | `TINYKEEL_ADDR` | `:8090` | The address and port to listen on |
| `--data` | | `/var/lib/tinykeel` | Where TinyKeel keeps its database, logs and certificate |
| `--url` | `TINYKEEL_URL` | from each request | The panel's public URL, when you run your own reverse proxy |
| `--acme-server` | `TINYKEEL_ACME_SERVER` | Let's Encrypt | Another ACME server, such as Let's Encrypt's staging server for testing |
| `--dry-run` | `TINYKEEL_DRY_RUN=1` | off | Prints server commands instead of running them, for working on the UI locally |

To change a flag on the server, edit the service:

```bash
sudo systemctl edit tinykeel --full
sudo systemctl restart tinykeel
```
