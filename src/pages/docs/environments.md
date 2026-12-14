---
layout: ../../layouts/DocsLayout.astro
title: Staging and environments
description: Give a site a staging, preview or dev environment on its own branch, domain, .env and database, then promote the exact commit it runs to production.
---

## What an environment is

An environment is a full copy of a site's setup: the same repository, project type, runtime versions, deploy script, workers and scheduler. It's deployed from **its own branch** to **its own domain**, and it has its own releases, `.env`, logs, Commands page, HTTPS certificate and push-to-deploy webhook.

Production is the site you created first. Switch between a site's environments from the menu at the top of its sidebar.

## Adding one

On the site's **Environments** page, choose:

- **Name**: `staging`, `preview`, `dev` or your own.
- **Branch**: for example `develop` or `staging`.
- **Domain**: for example `staging.example.com`, pointing at the same server.
- **Copy production's variables**: on by default. Untick it to start from `.env.example` instead.

The environment deploys right away.

## Variables

The copied `.env` is adjusted for the new environment:

- `APP_ENV` becomes the environment's name, and `APP_URL` its address.
- URLs, allowed hosts and cookie domains that name production's domain (`SESSION_DOMAIN`, `ALLOWED_HOSTS`, `NEXT_PUBLIC_SITE_URL` and the like) get the new domain.
- Database settings point at the environment's own database (below).
- Everything else, including mail, payment and API keys, is copied as it is. **Swap live credentials for test ones** on the environment's Env variables page.

## Databases

- A site whose MySQL or PostgreSQL database TinyKeel manages gets a **separate database** for each environment, of the same engine. Staging's migrations and test data never touch production's.
- A site using Redis shares the server's Redis, with a key prefix of the environment's own, so cache and queue keys never mix.
- SQLite files live in each environment's own folder anyway.
- If production's `.env` points at a database server TinyKeel doesn't manage, the copy points there too. Change it on the environment's Env variables page.

To give staging realistic data, [import](/docs/importing) a production backup into its database.

## Promote to production

On an environment, **Promote to production** deploys the **exact commit** that environment runs to production, through production's normal deploy: backup first, deploy script, migrations, health check, and rollback if it fails.

Production keeps following its own branch. Merge the change there too, or production's next deploy (or push) builds that branch's tip again.

## Pull request previews

> New in TinyKeel v0.4.9.

With previews on, every pull request in the site's repository gets its own environment at `pr-<number>.<preview domain>`, such as `pr-42.preview.example.com`:

- **Created** when the pull request opens, from its branch, with its own database (when production's is managed by TinyKeel), its own Redis prefix and a copy of production's `.env`, like any environment.
- **Deployed again** on every push to the pull request.
- **Deleted**, with its database, when the pull request is closed or merged.
- **HTTPS** if production has it, and production's [password](/docs/sites#password-protection) if it has one.
- TinyKeel **comments the link** on the pull request.

To turn it on:

1. Turn on **push to deploy** for the production site (Settings → Git); previews use the same GitHub webhook.
2. Add a wildcard DNS record pointing at the server, such as `*.preview.example.com`.
3. On the **Environments** page, under **Pull request previews**, enter `preview.example.com` and press **Turn on**.

Pull requests from forks aren't previewed: their code would run on your server. At most 5 previews run at once; past that, you get a notification instead.

## Deleting an environment

Delete it from its own **Settings** page, like any site. Its database is kept and detached, like any deleted site's. A production site can't be deleted while it still has environments.
