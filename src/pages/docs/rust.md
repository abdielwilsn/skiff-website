---
layout: ../../layouts/DocsLayout.astro
title: Rust apps
description: Deploy Laravel Rust, Axum, Actix, Rocket or any Rust web server. TinyKeel compiles it on the server, keeps the build cache between deploys, and runs the binary behind Nginx.
---

## Frameworks

On **New site**, pick one of these:

| Framework | What TinyKeel sets up |
|---|---|
| **Laravel Rust (beta)** | The app server, the front end built with Vite, migrations on every deploy, and optional queue workers and scheduler |
| **Axum, Actix, Rocket or other Rust server** | The app server. Node.js is optional, used only if the repository has a `package.json` |

When you pick a repository, TinyKeel reads its top-level files and chooses the framework for you. A `Cargo.toml` that depends on `laravel-rust` means Laravel Rust; any other `Cargo.toml` means a plain Rust server.

## How Rust is installed

The first Rust deploy:

1. Installs a C linker, `pkg-config` and OpenSSL headers with apt.
2. Downloads `rustup-init` from `static.rust-lang.org` (checksum-verified).
3. Installs the **stable** toolchain into `/opt/tinykeel/rust`.

The toolchain is owned by root. Sites run its `cargo` and `rustc` directly, so a `rust-toolchain.toml` in your repository can't make TinyKeel download other toolchains. TinyKeel checks for a new stable release at most once a week, during a deploy.

## Builds

The default deploy script:

1. Builds the front end if there's a `package.json` (`npm ci`, then `npm run build`).
2. Runs `cargo build --release`, adding `--locked` when `Cargo.lock` is committed.
3. Copies the binary to **`bin/app`** in the release.
4. For Laravel Rust, runs `bin/app migrate --force` before the release goes live.

If your package has more than one binary, add `--bin <name>` to the `cargo build` line on the **Settings** page.

**Build cache.** Each site keeps its `target/` folder between deploys (in `shared/.cargo-target`), so a deploy recompiles only what changed. The first build of a project takes a few minutes; later ones usually take seconds. Crates downloaded from crates.io are shared by all sites. When Rust is updated, the cache is cleared once, because a new compiler can't reuse the old one's output. **Clear the build cache** on the **Commands** page clears it by hand.

**Memory.** Compiling Rust needs memory, and on a server with too little, `rustc` gets killed. TinyKeel runs as many parallel compile jobs as available memory allows (about 1.5 GB each), and provisioning adds swap to servers with less than 2 GB. If memory and swap together are still under 2 GB, the deploy log warns you. Add more swap, or use a bigger server.

## Running the app

The start command (`bin/app` by default) runs as a systemd service, `tinykeel-<domain>-app`, as the `tinykeel` user in the live release, with:

- `PORT` and `SERVER_PORT` set to the site's port, and `HOST` and `SERVER_HOST` set to `127.0.0.1`. TinyKeel sets these last, so a value in `.env` can't move the app away from the port Nginx proxies to;
- `APP_BASE_PATH` set to the live release;
- the variables in the site's `.env`.

Your app must listen on `$PORT` (or `$SERVER_PORT`). For Axum:

```rust
let port = std::env::var("PORT").unwrap_or_else(|_| "3000".into());
let listener = tokio::net::TcpListener::bind(format!("127.0.0.1:{port}")).await?;
```

Nginx forwards the domain to the app, and serves `/build/` (Vite's fingerprinted assets in `public/build`) itself, with a one-year cache. WebSockets and server-sent events are passed through.

The app restarts if it crashes, and on every deploy, rollback and `.env` save. If a new release doesn't start, the previous one is put back automatically. Rollbacks are instant, because every release keeps its own `bin/app`.

## Laravel Rust

[Laravel Rust](https://laravel.com/rust) is Laravel's Rust framework, released as a beta on December 1, 2026. TinyKeel runs it the way its deployment guide describes.

- **`.env`.** On the first deploy, TinyKeel creates `.env` from `.env.example` with `APP_ENV=production` and `APP_DEBUG=false`, and generates an `APP_KEY`.
- **Database.** With a new MySQL or PostgreSQL database, TinyKeel writes `DB_CONNECTION` and `DATABASE_URL`. Laravel Rust apps use PostgreSQL by default. For MySQL, switch the `laravel-rust` feature in `Cargo.toml` from `database-postgres` to `database-mysql`.
- **Migrations.** They're compiled into the binary and run with `bin/app migrate --force` before the new release takes traffic.
- **`storage/`** is shared between releases, so uploads, logs and a SQLite database survive deploys. For SQLite, set `DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc`.
- **Queue workers and scheduler.** These are on the site's **Processes** page. Workers run `bin/app queue:work` (with your options, e.g. `redis --tries=3`) and restart on every deploy. The scheduler runs `bin/app schedule:run` every minute, and `bin/app schedule:interrupt` after each deploy so sub-minute tasks pick up the new build.
- **Trusted proxies.** Nginx is on the same server, so trust it in `src/app.rs` to get the right client IPs and `https` URLs:

```rust
middleware.trust_proxies(["127.0.0.1"]);
```

Laravel Rust is in beta: its commands and configuration may change before 1.0.

## Commands

The **Commands** page runs in the live release with Rust on `PATH`. It has shortcuts for:

- `rustc --version`;
- the Laravel Rust commands `bin/app migrate --force`, `bin/app list` and `bin/app route:list`;
- the build cache's size, and clearing it.
