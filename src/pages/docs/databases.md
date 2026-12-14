---
layout: ../../layouts/DocsLayout.astro
title: Databases, Redis and search
description: Install MySQL, PostgreSQL, Redis, Meilisearch and Typesense when you need them, give each site its own database, user and search key, and have the connection written into .env for you.
---

## Installing a database server

None of them are part of provisioning. On the **Databases** page, install each one the first time you need it. All of them listen on `127.0.0.1` only, so they can't be reached from the internet.

| Service | Details |
|---|---|
| **MySQL 8** | From Ubuntu's packages. TinyKeel administers it as root over the Unix socket, so no root password exists. On servers with less than 2 GB of RAM, a config file trims it to fit (no performance schema, a 64–128 MB buffer pool, 50 connections). |
| **PostgreSQL** | From Ubuntu's packages (16 on Ubuntu 24.04). Administered as the `postgres` system user. On small servers, `shared_buffers` and `max_connections` are lowered. |
| **Redis** | From Ubuntu's packages, with a password TinyKeel generates (shown on the Databases page). |

PHP's `mysql` and `pgsql` extensions come with every PHP version.

## A database for a site

**New site → Database** creates a MySQL or PostgreSQL database and a user of the same name with a random password, and writes the connection into `.env` on the first deploy, before migrations run:

- **Laravel**: `DB_CONNECTION` (`mysql` or `pgsql`), `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`.
- **Everything else**: `DATABASE_URL`, such as `postgres://user:password@127.0.0.1:5432/name` or `mysql://user:password@127.0.0.1:3306/name`, which dj-database-url, Prisma, Drizzle, SQLAlchemy and most libraries read. Your app still needs its driver, such as `psycopg` or `pg`.

### Standalone databases

On the **Databases** page you can also:

- create a database that isn't attached to any site;
- **attach** one to a deployed site: its `.env` is updated, Laravel migrations run, and other apps restart;
- **detach** one (the site's `.env` isn't changed);
- reveal a database's password;
- **import** a dump into it (see [Importing a database](/docs/importing));
- delete a database, after typing its name.

Each user can only reach its own database. PostgreSQL databases are owned by their own role, and other roles can't even connect.

## SQLite

Laravel's `database/database.sqlite` and Django's `db.sqlite3` live in the site's `shared/` folder, so they survive deploys. They're backed up and can be restored and imported like the others.

## Redis

Connect Redis when creating a site, or with **Use Redis** on its Overview:

- **Laravel** gets `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` and a `REDIS_PREFIX` of its own, such as `app_example_com_`, so sites and their staging environments never see each other's keys. Optionally (on by default) `CACHE_STORE`, `SESSION_DRIVER` and `QUEUE_CONNECTION` switch to `redis`. TinyKeel installs the `phpredis` extension.
- **Other apps** get `REDIS_URL=redis://default:password@127.0.0.1:6379/0`.

The site's app or workers restart to pick it up. Redis isn't backed up: it holds caches, sessions and queued jobs, which are meant to be short-lived.

## Search engines

> New in TinyKeel v0.4.9.

The **Databases & search** page installs **Meilisearch** or **Typesense** in one click. Both listen on this server only:

- **Meilisearch**: the official binary, as the `meilisearch` service on `127.0.0.1:7700`, data in `/var/lib/meilisearch`. Indexing uses at most a quarter of the server's memory.
- **Typesense**: the official package, as the `typesense-server` service on `127.0.0.1:8108`, data in `/var/lib/typesense`.

Connect a site with **Use Meilisearch** or **Use Typesense** on its Overview. Each site gets its own key, which only works for indexes (collections) starting with the site's prefix, like `app_example_com_`, so sites and their staging environments can't read or change each other's data. Laravel sites are set up for [Scout](/docs/laravel#search-with-laravel-scout); other apps get `MEILISEARCH_HOST` and `MEILISEARCH_KEY` (or `TYPESENSE_HOST`, `TYPESENSE_PORT`, `TYPESENSE_PROTOCOL` and `TYPESENSE_API_KEY`), and `SEARCH_INDEX_PREFIX` to name their indexes with.

## Database browser

> New in TinyKeel v0.5.0.

**Browse** next to a database (on Databases & search, or on its site's Overview) opens it in the panel: no SSH tunnel, phpMyAdmin or Adminer needed. It works for MySQL, PostgreSQL and Laravel's SQLite file (`database/database.sqlite`; **Browse SQLite** on the site's Overview).

- **Tables** on the left, with their approximate row counts. Over 8 tables, a filter box appears.
- **Rows**: 50 at a time. Click a column's name to sort by it; pick a column and type to show only rows that contain that text. NULL shows as *NULL* in italics, unlike the text "NULL".
- **Structure**: each column's type, whether it can be NULL, its default and key, and the table's indexes.
- **SQL**: run any query. It's **read-only** unless you tick **Allow changes** and confirm, so a stray `DELETE` does nothing by accident. Results show up to 1,000 rows; a query stops after 30 seconds. <kbd>Ctrl</kbd> + <kbd>Enter</kbd> runs it. SQLite runs one statement at a time.
- **Download CSV**: a table's rows (up to 100,000) as a CSV file.

Queries run as the database's own user, never as MySQL's or PostgreSQL's administrator, so the browser can do exactly what the site can. SQLite files are opened as the site's user. Queries with changes allowed are noted in TinyKeel's log (`journalctl -u tinykeel`). Take a backup first (Backups page) before changing data by hand.

## Connecting from your computer

Databases only listen on localhost. Use an SSH tunnel, then connect your client (TablePlus, DBeaver, pgAdmin…) to `127.0.0.1` on the local port, with the database's user and password from the Databases page:

```bash
ssh -N -L 3307:127.0.0.1:3306 root@your-server   # MySQL
ssh -N -L 5433:127.0.0.1:5432 root@your-server   # PostgreSQL
```

Most clients can also open the SSH tunnel themselves ("Connect over SSH").

## On the server

As root, without passwords:

```bash
mysql                                     # MySQL, as root over the socket
sudo -u postgres psql                     # PostgreSQL superuser
sudo -u postgres psql -d app_example_com
```

Passwords are stored in TinyKeel's root-only database so the panel can show them, and reach the database over stdin, so they never appear in job logs or process lists.
