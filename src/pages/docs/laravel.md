---
layout: ../../layouts/DocsLayout.astro
title: Laravel and PHP
description: PHP versions per site, queue workers, the scheduler, storage and everything else specific to Laravel apps.
---

## PHP versions

Each site picks PHP **8.2, 8.3, 8.4 or 8.5**. New sites default to 8.4, which Laravel 13 needs. A version is installed the first time a site uses it, with FPM, the CLI and these extensions: mbstring, xml, curl, zip, bcmath, intl, sqlite3, mysql, pgsql and gd. `phpredis` is added when a site connects Redis.

- PHP comes from Ubuntu's own packages when Ubuntu ships that version, and from [packages.sury.org](https://packages.sury.org/php/) (the maintained successor of `ppa:ondrej/php`) otherwise. Servers set up with the old PPA are moved over automatically.
- Each version gets its own PHP-FPM pool for the `skiff` user, in `ondemand` mode: no idle workers, so unused versions cost almost nothing. How many requests it runs at once is set on the Server page ([Performance](/docs/server#performance)).
- During deploys and commands, `php` and `composer` are the site's version.

To change versions, pick another one on the site's Overview. It applies on the next deploy, and the site's Nginx config moves to the matching FPM socket.

### Extra PHP extensions

Install them over SSH for the version you use, then reload FPM:

```bash
sudo apt-get install php8.4-imagick
sudo systemctl reload php8.4-fpm
```

## Queue workers

On a Laravel site's Overview, the **Queue workers & scheduler** card sets:

- **Worker processes** (0–10): each runs `php artisan queue:work` as a systemd service, `skiff-<domain>-worker@N`, as the `skiff` user in the live release, with the site's PHP.
- **Options**: passed to `queue:work`, for example `redis --queue=high,default --tries=3 --timeout=90`.

Workers restart if they crash, and after every deploy, rollback and `.env` change, so they always run the current code. **Restart workers** restarts them by hand.

Using Horizon instead? Set worker processes to 0, run Horizon as a service of your own (see [long-running processes](#other-long-running-processes)), and add `php artisan horizon:terminate` to the end of the deploy script so it restarts on new code.

## The scheduler

Turn on **Scheduler** to run `php artisan schedule:run` every minute through a systemd timer, `skiff-<domain>-schedule.timer`. Its output is on the site's Logs page.

## Storage and files

- `storage/` lives in `shared/storage` and is linked into every release, so uploads, logs and caches survive deploys.
- Run `php artisan storage:link` once from the Commands page if your app serves files from `storage/app/public`.
- Laravel's SQLite database, `database/database.sqlite`, lives in `shared/database/` and is included in backups.

## Caching

The default deploy script runs `config:clear` and `route:clear` before building, then `php artisan optimize` at the end. When you save `.env` in the panel, the config cache is rebuilt for you. If you call `env()` outside config files, those values are frozen by the cache; read them through `config()` instead.

## Vite and frontend assets

If the repository has a `package.json`, the deploy installs the site's Node.js version and runs `npm ci` (or `npm install`) and `npm run build`, so `public/build/manifest.json` exists before the site goes live. Choose **None** for Node.js on the Overview to skip it.

Files in `public/build/` are served with a year-long browser cache and compressed. Vite puts a hash of each file's content in its name, so a deploy that changes a file also changes its name, and browsers fetch the new one.

## Speeding up a Laravel app

Beyond the [server's Performance settings](/docs/server#performance):

- **Use Redis** (the button on the Overview) for cache, sessions and the queue, instead of the database or files.
- The default deploy script runs `php artisan optimize`. With Filament, add `php artisan filament:optimize` to cache its components and icons.
- Set `LOG_LEVEL=warning` in production, so every request doesn't write debug lines.
- Give slow work to the queue, with enough **queue workers**, and separate queues for jobs that shouldn't wait behind each other.
- Find slow queries and pages with [Laravel Pulse](https://laravel.com/docs/pulse) or [Nightwatch](https://nightwatch.laravel.com) before guessing; missing database indexes are the usual cause.

## Reverb (websockets)

> Reverb support is new in Skiff v0.4.7.

Skiff runs [Laravel Reverb](https://laravel.com/docs/reverb) for a site on its own domain, so browsers connect to `wss://your-domain/app/…` with no extra port or subdomain.

1. Install Reverb in your app if you haven't: `php artisan install:broadcasting --reverb` on your computer, then commit and push.
2. Deploy the site.
3. On the site's Overview, press **Turn on Reverb** in the **Reverb (websockets)** card.

Skiff then:

- **fills in `.env`**: `REVERB_HOST` becomes the site's domain, `REVERB_PORT` 443 and `REVERB_SCHEME` https (80 and http until the site has HTTPS). `REVERB_APP_ID`, `REVERB_APP_KEY` and `REVERB_APP_SECRET` are kept if set, or generated. `VITE_REVERB_*` variables that refer to these (as Laravel's do) follow;
- **runs Reverb** as the service `skiff-<domain>-reverb` on a local port, as the `skiff` user in the live release, restarted if it crashes and after every deploy;
- **passes two paths to it in Nginx**: `/app/<REVERB_APP_KEY>` (the websocket) and `/apps/<REVERB_APP_ID>/…` (the API your app sends events to). Only those exact paths, so your own routes under `/app` keep working;
- **deploys the site** if the address changed, so the front end is built with it.

Your app sends events through the same address, so set `BROADCAST_CONNECTION=reverb` in `.env` (Laravel's installer does). Turning HTTPS on or off, or [changing the domain](/docs/sites#changing-a-sites-domain), updates Reverb's settings too; deploy afterwards so the front end picks them up. Reverb's output is on the site's Logs page.

Moving from a server where Reverb listened on its own port (such as `reverb:start --port=8080`)? Skiff's setup replaces that: the old `REVERB_HOST` and `REVERB_PORT` are overwritten, and nothing needs to listen on 8080.

## Octane

> Octane support is new in Skiff v0.4.8.

[Laravel Octane](https://laravel.com/docs/octane) boots your app once and keeps it in memory, so each request skips Laravel's startup. Requests are often 2 to 5 times faster, most noticeably for APIs. Because it changes how your app runs, **it's off unless you turn it on**, site by site.

Before turning it on:

1. **Install Octane in your app**, on your computer: `composer require laravel/octane`, then `php artisan octane:install --server=frankenphp`. Commit, push and deploy.
2. **Check your code doesn't keep request data between requests**: static properties, singletons that hold the current user or request, arrays that keep growing. Octane's docs list what to look for. Try it on a [staging environment](/docs/environments) first.
3. **Trust Skiff's Nginx as a proxy**, so the app sees HTTPS and visitors' IP addresses. In `bootstrap/app.php`: `->withMiddleware(fn ($m) => $m->trustProxies(at: '127.0.0.1'))`.

Then press **Turn on Octane** on the site's Overview, and tick the box. Skiff:

- installs [FrankenPHP](https://frankenphp.dev) on the server, once (about 170 MB);
- runs `php artisan octane:start --server=frankenphp` as the service `skiff-<domain>-octane`, on a local port, from the live release;
- sends the site's PHP requests to it in Nginx. Nginx still serves static files, and **PHP-FPM stays as the fallback**: if Octane is restarting or down, PHP-FPM answers instead of an error page.

Octane restarts on every deploy, rollback, `.env` save and command, so it always runs the current code and settings. Its output is on the site's Logs page. **Turn off Octane** sends requests back to PHP-FPM straight away.

FrankenPHP runs its own build of PHP (the latest version, with the common extensions), not the PHP version chosen for the site. Queue workers, the scheduler and commands keep using the site's PHP.

## Other long-running processes

Skiff supervises queue workers, the scheduler, Reverb and Octane. For Horizon or a custom daemon, create a systemd service over SSH, running as `skiff` in `/home/skiff/<domain>/current`, and restart it from your deploy script.

## Common Laravel settings

| `.env` key | Recommended |
|---|---|
| `APP_ENV` | `production` |
| `APP_DEBUG` | `false` |
| `APP_URL` | `https://your-domain` |
| `LOG_CHANNEL` | `daily` or `stack` |
| `SESSION_DRIVER`, `CACHE_STORE`, `QUEUE_CONNECTION` | `redis` with Redis connected, otherwise `database` |
