---
layout: ../../layouts/DocsLayout.astro
title: Creating and managing sites
description: A site is one app from one repository branch, served at one domain. Here's what you choose when you create one and what each of its pages does.
---

## Creating a site

Use **New site**, or **Deploy** next to a repository on the **Repositories** page.

| Field | What it does |
|---|---|
| **Repository** | `owner/name` or a GitHub URL. Private repositories work once [GitHub is connected](/docs/github). |
| **Branch** | The branch every deploy fetches, such as `main`. |
| **Framework** | Picks the project type and defaults: Laravel, a Node.js framework, a static-site builder, a Python framework, Rust or Go. TinyKeel reads the repository and picks one for you. |
| **Domain** | A domain pointing at the server, or the server's IP address for a quick test. One site per domain. |
| **PHP / Node.js / Python** | The runtime versions this site uses. Each is installed the first time a site needs it. |
| **Start command** | Node, Python, Rust and Go apps: the command that starts the server. It must listen on `$PORT`. |
| **Output folder** | Static sites: the folder the build writes, such as `dist`. |
| **Database** | Create a MySQL or PostgreSQL database for the site. |
| **Redis** | Connect the server's Redis, with a key prefix of the site's own. |

The domain and branch are fixed once the site exists. To serve the app at another domain or from another branch, add an [environment](/docs/environments) or create a new site.

### Using the server's IP

Using the IP address as the domain is handy for a first try. A server has one IP, so only one site can use it, and HTTPS needs a real domain. You can also use a `.test` domain together with your computer's hosts file.

## The site's pages

Each site has a sidebar with these pages:

- **Overview**: status, runtime versions, the database, Redis and search connections, a summary of what's running, recent activity, and **Maintenance**.
- **Deployments**: the deploy history with logs, the kept releases, and **Roll back**. See [How deploys work](/docs/deploys).
- **Environments**: staging and other environments of this site. See [Staging and environments](/docs/environments).
- **Domains**: the site's domain, its other domains (aliases and redirects), HTTPS, and changing the domain. See [Domains and HTTPS](/docs/https).
- **Processes**: what keeps running for the site: queue workers and the scheduler, daemons such as Horizon, Reverb and Octane for Laravel; the app server for Node.js, Python, Rust and Go apps (plus queue workers and the scheduler for Laravel Rust); and [cron jobs](#cron-jobs). See [Daemons](#daemons).
- **Speed**: how fast the site answers real visitors, and a speed test with advice. See [Speed](#speed).
- **Env variables**: the site's `.env`. See [Environment variables](/docs/environment-variables).
- **Commands**: run Artisan, npm, Django or shell commands in the site. See [Commands and logs](/docs/commands-and-logs).
- **Logs**: app, worker and scheduler output, and `laravel.log`.
- **Settings**: push-to-deploy, the deploy script, [password protection](#password-protection), a static site's output folder, and deleting the site.

While a job runs for a site, a bar at the top of its pages links to the job's log.

## Finding things

Press **Ctrl K** (**⌘K** on a Mac) or <kbd>/</kbd> anywhere in the panel and type what you're after. It searches sites (by their other domains too), every page and section of the current site, server pages and settings, recent jobs, databases and these docs, and it knows the words people use: `ssl` finds HTTPS, `2fa` two-factor login, `horizon` daemons, `cron` cron jobs. Small typos are fine. It also runs actions: **Deploy**, **Maintenance mode**, **Run a speed test**. With nothing typed, it shows the pages you opened recently.

The panel is dark by default. To change it, open the account menu (your name at the bottom of the sidebar) and choose **Light**, or **System** to follow your computer's setting; or type "light theme" in the search. The choice is remembered in that browser.

## Maintenance mode

> New in TinyKeel v0.4.9.

**Maintenance** on a deployed site's Overview shows visitors a "back soon" page with status 503 (so search engines keep its pages), until **Bring back up**. The job log and a bar on the site's pages give you a **bypass link**, `https://<domain>/<secret>`: open it and you can use the site as usual for 12 hours, to check a fix before letting everyone back in.

- **Laravel** sites use Laravel's own maintenance mode (`php artisan down --secret=…`), with your app's `503` error page if it has one. Queue workers wait until it's back up. It stays on across deploys, and `php artisan up` from Commands also ends it.
- **Other sites** get it from Nginx, with a simple page of TinyKeel's.

## Daemons

> New in TinyKeel v0.4.9.

A daemon is any command kept running for a site: Laravel Horizon, Pulse's `php artisan pulse:check`, Nightwatch's agent, a Node.js worker, a Celery worker. Add one on the site's **Processes** page with a name, the command and how many copies to run. TinyKeel runs each as a systemd service (`tinykeel-<domain>-daemon-<name>@N`) that:

- runs as the `tinykeel` user in the live release, with the site's PHP, Node.js or Python first on `PATH`;
- restarts if it crashes, and is restarted on every deploy, rollback and `.env` save;
- gets the site's `.env` in its environment, for Node.js and Python apps (Laravel reads `.env` itself);
- knows which copy it is from `$TINYKEEL_PROCESS` (1, 2, …).

Its output is on the site's **Logs** page. **Restart all** restarts every daemon; removing one stops it and deletes its service.

## Changing runtime versions

On the Overview, change the PHP, Node.js or Python version and save. The change takes effect on the next deploy: TinyKeel installs the version if needed, builds with it, and points the site's Nginx config at the matching PHP-FPM pool.

## Files on the server

```
/home/tinykeel/<domain>/
  current -> releases/20261122141530   the live release
  releases/<id>/                        the last five releases
  shared/.env                           kept across deploys
  shared/storage/                       Laravel's storage folder
  shared/database/database.sqlite       Laravel's SQLite database, if used
```

Everything belongs to the `tinykeel` user. Nginx configs live in `/etc/nginx/sites-available/<domain>`, and app services are named `tinykeel-<domain>-app`, `tinykeel-<domain>-worker@N` and `tinykeel-<domain>-schedule`.

You can edit a site's Nginx config by hand. TinyKeel keeps your edits (and certbot's) when it changes the PHP version or HTTPS settings.

## Changing a site's domain

To move a site to another domain, such as from `app.example.com` to `use.example.com`:

1. Point the new domain's DNS at the server (an **A record**, or a `CNAME` to a name that already points there).
2. On the site's **Domains** page, under **Change domain**, enter the new domain, tick the box and press **Change domain**.

> Changing a site's domain is new in TinyKeel v0.4.6.

The change runs as a job:

- **The site's files move** to `/home/tinykeel/<new domain>`, along with its git cache. Its code, `shared/` folder (`.env`, `storage/`, SQLite database), database, settings and push-to-deploy hook stay as they are.
- **Nginx serves the new domain** right away, and the **old domain stops being served**. Any custom edits to the site's Nginx config are replaced with TinyKeel's default, because the old config named the old domain and its certificate.
- **`.env` follows the new domain**: `APP_URL` and variables that hold the site's address, such as `SESSION_DOMAIN`, `SANCTUM_STATEFUL_DOMAINS` or `ALLOWED_HOSTS`. Mail, database and cache settings aren't changed, so `MAIL_FROM_ADDRESS` keeps its address.
- **Queue workers, the scheduler or the app** restart under their new names.
- **HTTPS:** the old domain's certificate doesn't cover the new one, so it's deleted. If the site had HTTPS, the job gets a certificate for the new domain (untick the box to skip that). Behind Cloudflare, see [Behind Cloudflare](/docs/https#behind-cloudflare) first.
- **Then the site deploys** at its new path.

Until that deploy finishes, the old folder is a link to the new one, so the live release keeps working; the deploy removes it. Releases from before the change can still be rolled back to. A Python app's releases from before the change can't, since their virtualenvs name the old folder.

The site's Redis prefix and the name of its MySQL or PostgreSQL database stay as they were, so cached data, queued jobs and sessions carry over. The site's other domains stay too, and redirects then point at the new domain. Visitors to the old domain see nothing; to send them to the new one, add the old domain back as a [redirect](/docs/https#other-domains-aliases-and-redirects) once the change is done.

## Cron jobs

> New in TinyKeel v0.4.9.

Run a command on a schedule, for any kind of site: a nightly report, cleaning up old files, a sitemap. On the site's **Processes** page, **Add a cron job** takes a name, the command and a schedule in cron's syntax: `minute hour day month weekday`, like `*/5 * * * *` (every 5 minutes), `0 3 * * *` (03:00 every day) or `30 9 * * 1-5` (09:30 on weekdays), or `@hourly`, `@daily`, `@weekly`, `@monthly`. Times are the server's (usually UTC).

Each job is a systemd timer, `tinykeel-<domain>-cron-<name>`, that runs the command as the `tinykeel` user in the live release (with the site's `.env` loaded for Node.js, Python and static sites). If a run is still going when the next is due, the next is skipped. The page shows how each job last went and when it runs next; **Run now** starts it straight away. Output goes to the site's **Logs**, and a failed run triggers a [notification](/docs/notifications) if server trouble notifications are on.

Laravel's own scheduler (`schedule:run` every minute) is still the way to run Laravel's scheduled tasks; cron jobs are for everything else. If you give a day of the month and a weekday, both have to match (cron runs on either).

## Password protection

> New in TinyKeel v0.4.9.

**Settings → Password protection** asks visitors for a username and password before showing any page, so a staging environment or preview isn't public. Browsers ask once and remember it. Optionally, list addresses that don't need the password (an office, a VPN): single addresses or ranges like `10.0.0.0/8`.

Let's Encrypt's checks still get through, so HTTPS keeps renewing, and so does this server itself (TinyKeel's speed test). The password is stored as a bcrypt hash. Pull request previews get production's password, if it has one.

## Speed

> New in TinyKeel v0.4.9.

The site's **Speed** page has two parts.

**Last 24 hours.** Nginx logs every page request (not images, CSS or JavaScript) with how long it took. The page shows the number of requests, the typical (median) response time, the time the slowest 5% take longer than, server errors, a chart by hour, and the slowest and busiest pages. Numbers in paths are grouped (`/posts/:id`), and query strings are ignored. Logging starts with the site's next deploy, or with **Start measuring**.

**Speed test.** Loads a page five times from the server, then every file it uses, and gives advice: how long the server takes to start answering, whether text is compressed and files are cached by browsers, large images, page weight, and HTTP/2. For Laravel it also checks `APP_DEBUG`, the cache driver, OPcache and Octane, and points at the slowest pages. It measures the server itself, so your visitors' own connection adds to these times.

## Deleting a site

**Settings → Delete site** (type the domain to confirm) removes:

- the site's folder, including `.env` and any SQLite database in it,
- its Nginx config, certificate and services,
- the push-to-deploy webhook on GitHub.

Your repository is untouched, and so is the site's MySQL or PostgreSQL database: it's detached and stays on the **Databases** page until you delete it there. Back up anything in `shared/` you want to keep first. A production site with other environments can't be deleted until those are deleted.
