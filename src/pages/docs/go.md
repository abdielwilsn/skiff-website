---
layout: ../../layouts/DocsLayout.astro
title: Go apps
description: Deploy any Go web server (net/http, Gin, Echo, Fiber, Chi). TinyKeel compiles it on the server with the latest Go, keeps the build cache between deploys, and runs the binary behind Nginx.
---

## Creating a Go site

On **New site**, pick **Go**. When you pick a repository, TinyKeel spots its `go.mod` and chooses Go for you. Node.js is optional; it's used only if the repository has a `package.json`, for example to build a front end that the app embeds or serves.

## How Go is installed

The first Go deploy downloads the latest stable Go from [go.dev](https://go.dev/dl/) into `/opt/tinykeel/go`, checking it against the SHA-256 in go.dev's own release list. Go is owned by root. TinyKeel checks for a new release at most once a week, during a deploy. If go.dev can't be reached, the deploy carries on with the Go it has.

If your `go.mod` asks for a newer Go than the one installed (its `go` or `toolchain` line), Go fetches that version itself, verified by Go's checksum database. A C compiler is installed too, so packages that use cgo, such as `mattn/go-sqlite3`, build.

## Builds

The default deploy script:

1. Builds the front end if there's a `package.json` (`npm ci`, then `npm run build`).
2. Finds the main package: the repository root if it has `package main`, otherwise the first one under `cmd/` (for example `cmd/server`).
3. Runs `go build -trimpath -ldflags "-s -w" -o bin/app` on it.

To build a different package, set `PKG` in the deploy script on the **Settings** page, for example `PKG=./cmd/api`.

**Build cache.** Each site keeps Go's build cache between deploys (in `shared/.go-build`), so a deploy recompiles only what changed. Downloaded modules are shared by all sites, in the `tinykeel` user's `~/go`. A `vendor/` folder is used automatically when the repository has one. **Clear the build cache** on the **Commands** page clears it by hand.

## Running the app

The start command (`bin/app` by default) runs as a systemd service, `tinykeel-<domain>-app`, as the `tinykeel` user in the live release, with:

- `PORT` set to the site's port and `HOST=127.0.0.1`. TinyKeel sets these last, so a value in `.env` can't move the app away from the port Nginx proxies to;
- `GIN_MODE=release`, unless `.env` sets it;
- the variables in the site's `.env`.

Your app must listen on `$PORT`:

```go
addr := os.Getenv("HOST") + ":" + os.Getenv("PORT")
log.Fatal(http.ListenAndServe(addr, router))
```

Nginx forwards the domain to the app, passing WebSockets and server-sent events through. The app restarts if it crashes, and on every deploy, rollback and `.env` save. If a new release doesn't start, the previous one is put back automatically. Rollbacks are instant, because every release keeps its own `bin/app`.

## Databases

With a new MySQL or PostgreSQL database, TinyKeel writes `DATABASE_URL` into `.env`, and with Redis, `REDIS_URL`. Read them with `os.Getenv`. Run migrations in the deploy script, after the build, for example `bin/app migrate` or `go run github.com/pressly/goose/v3/cmd/goose ...`.

## Workers and cron jobs

A background worker in the same binary (for example `bin/app worker`) runs as a [daemon](/docs/sites#daemons). Scheduled commands run as [cron jobs](/docs/sites#cron-jobs).

## Commands

The **Commands** page runs in the live release with Go on `PATH`. It has shortcuts for `go version`, listing modules and outdated ones, the build cache's size, and clearing it.
