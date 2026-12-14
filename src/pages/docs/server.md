---
layout: ../../layouts/DocsLayout.astro
title: Server and services
description: What provisioning installs, how TinyKeel keeps small servers lean, and the Server page's health view.
---

## Provisioning

**Provision server** on the dashboard installs what every site needs:

- **Nginx**, with Ubuntu's default site removed;
- **PHP 8.4** with FPM and the common extensions, plus **Composer**;
- **Git**, curl, unzip and other basics;
- a **swap file** on servers with less than 2 GB of RAM;
- the unprivileged **`tinykeel` user** that all sites run as.

It's safe to run again: it only adds what's missing. Everything else is installed the first time it's needed:

| Installed when | What |
|---|---|
| A site picks a PHP version | That PHP version and its FPM pool |
| A site has a `package.json` | That Node.js version, in `/opt/tinykeel/node` |
| The first Python site | uv and that Python version, in `/opt/tinykeel` |
| You install it on the Databases page | MySQL, PostgreSQL or Redis |
| The first HTTPS certificate | certbot and its Nginx plugin |

## Built for small servers

TinyKeel is designed to run comfortably on a 1 GB VPS:

- The panel itself idles at about 16 MB of RAM.
- PHP-FPM pools use `ondemand` workers, so idle sites use no PHP memory.
- MySQL and PostgreSQL are tuned down on machines with less than 2 GB of RAM, and given more memory on bigger ones (see [Performance](#performance)).
- Jobs (deploys, backups, installs) run one at a time, so two builds never compete for memory.
- `node_modules` is removed from releases that aren't live.

## Performance

> The Performance settings are new in TinyKeel v0.4.8.

The **Server** page's **Performance** card decides how the server's memory is shared out, with suggested values worked out from its RAM:

| Setting | What it does | Suggested |
|---|---|---|
| **PHP processes per PHP version** | How many PHP requests run at once, shared by every site on that PHP version. Processes start when requests arrive and stop after a minute idle, so a higher limit costs nothing until it's used. | About 40% of the RAM at 80 MB a process, from 5 to 64 (20 on a 4 GB server) |
| **MySQL memory** | InnoDB's buffer pool, which keeps data and indexes in memory so queries skip the disk. | A quarter of the RAM, up to 8 GB (1 GB on a 4 GB server) |

Saving runs a job: PHP-FPM reloads without dropping requests, and MySQL resizes its buffer pool while running, without a restart. MySQL sizes it in steps (1 GB once it has 1 GB or more, 128 MB below that), so TinyKeel rounds to the nearest step and says so in the job's log. New servers and newly installed PHP versions and MySQL start with the suggested values.

If pages slow down under load while CPU and memory are fine, PHP processes are usually the limit: requests wait for a free one. Raise it while memory allows. Each process of a Laravel app with Filament or Livewire uses roughly 60 to 100 MB, which you can check with:

```bash
ps --no-headers -o rss -C php-fpm8.4 | awk '{s+=$1; n++} END {print n" processes, average "int(s/n/1024)" MB"}'
```

**Don't check PHP files for changes (OPcache)** is off by default. PHP normally checks each cached file for changes every couple of seconds; with this on, it never does, which saves that work on every request. Code then only changes when PHP-FPM reloads, which TinyKeel does on every deploy and rollback, and with this on, also after a `.env` save or a command. Leave it off if you edit PHP files on the server by hand.

Two more things are on for every site, with nothing to set:

- **Compression**: Nginx gzips CSS, JavaScript, JSON, SVG and fonts, not only HTML.
- **Browser caching** for a Laravel site's Vite build (`/build/`): its file names change with their content, so browsers keep them for a year and still get new ones after a deploy. Existing sites get it on their next deploy.

## Server health

The **Server** page shows:

- CPU, memory, swap and disk use, load and uptime, with a 24-hour chart of each (sampled every minute and kept in memory, so it starts over when TinyKeel restarts);
- whether Nginx, PHP-FPM, MySQL, PostgreSQL, Redis and every site process (app servers, queue workers, schedulers) are running.

The dashboard repeats the key numbers and warns when the disk is over 85% full, memory is over 90% used, or a service has failed.

## Services TinyKeel manages

| Service | Name |
|---|---|
| The panel | `tinykeel` |
| A Node or Python app | `tinykeel-<domain>-app` |
| Laravel queue workers | `tinykeel-<domain>-worker@1`, `@2`… |
| Laravel scheduler | `tinykeel-<domain>-schedule.timer` |

Use the usual tools over SSH:

```bash
systemctl status tinykeel-example.com-app
systemctl restart 'tinykeel-example.com-worker@*'
journalctl -u tinykeel -n 100
```

## System updates

TinyKeel doesn't upgrade the operating system for you. Ubuntu installs security updates on its own with `unattended-upgrades`; the [Security page](/docs/security#automatic-security-updates) shows whether it's on, turns it on, and can let the server reboot at night when an update needs it. For everything else, run now and then:

```bash
sudo apt update && sudo apt upgrade
```

Reboot when Ubuntu asks for it (`/var/run/reboot-required` exists). All of TinyKeel's services start again on boot.
