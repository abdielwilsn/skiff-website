---
layout: ../../layouts/DocsLayout.astro
title: Domains and HTTPS
description: Point a domain at your server and get a free Let's Encrypt certificate for each site in one click.
---

## Pointing a domain at the server

At your DNS provider, create an **A record** for the domain (and an **AAAA record** if the server has IPv6) with the server's IP address. For `www`, add a record for `www.example.com` too and add it as a [redirect](#other-domains-aliases-and-redirects).

DNS changes can take a few minutes to an hour to spread. Check with:

```bash
dig +short example.com
```

## Enabling HTTPS

On the site's **Domains** page, press **Enable HTTPS**. TinyKeel:

1. Checks that the domain resolves, and warns if it points somewhere else.
2. Installs certbot and its Nginx plugin the first time (kept out of provisioning so small servers don't pay for it until needed).
3. Runs certbot, which adds the certificate and an HTTP-to-HTTPS redirect to the site's Nginx config, keeping any edits you made.
4. For Laravel, switches `APP_URL` to `https://` if it was the default `http://<domain>`, and refreshes the config cache.

The site's settings show the certificate's expiry date. Certbot's systemd timer renews it automatically, about 30 days before it expires.

### Requirements

- A real domain: not an IP address, `localhost` or a `.test` domain.
- Its A record points at this server.
- Port 80 is open to the internet, since Let's Encrypt checks over HTTP.
- The site has been deployed once.

## Other domains: aliases and redirects

> New in TinyKeel v0.4.9.

A site can answer on more than one domain. On its **Domains** page, under **Add a domain**, enter the domain and choose what it does:

- **Serve the site**: the same pages at that address too, such as `krave.ng` next to `app.krave.ng`, or while you move users from one domain to another.
- **Redirect**: visitors are sent to the site's own domain, keeping the path, with a permanent (301) redirect. Use it for `www.example.com` → `example.com` and for old domains, so search engines see one address.

Point the domain's DNS at the server first. If the site has HTTPS, its certificate is renewed to cover the new domain too; if Let's Encrypt can't verify it yet, nothing changes and the job says why. **Redirect instead** / **Serve the site instead** switches an alias, and **Remove** stops serving it (and drops it from the certificate).

The site's own domain stays its address: `APP_URL`, its folder, its certificate's name. If its Nginx config already lists other names in `server_name` (added by hand), the Domains page says so, and they're kept as domains of the site the next time you change these.

Under the hood: served domains are added to `server_name` in the site's server block; redirects, and the HTTP side of served domains on an HTTPS site, are in `/etc/nginx/sites-available/tinykeel-<domain>.aliases`, which TinyKeel rewrites when the domains change. One certificate, named after the site's domain, covers them all.

## Removing HTTPS

**Remove HTTPS** deletes the certificate and resets the site's Nginx config to TinyKeel's plain-HTTP template. Deleting a site also deletes its certificate.

## Behind Cloudflare

With Cloudflare's proxy on (the orange cloud next to the DNS record), visitors connect to Cloudflare, and Cloudflare connects to your server. TinyKeel notices when a domain resolves to Cloudflare and shows these steps on the site's **Domain & HTTPS** settings.

**Until the site has its own certificate, `https://` visitors get Cloudflare's error 525** ("SSL handshake failed"): Cloudflare connects over HTTPS, and the server turns away HTTPS for domains it has no certificate for. To get one:

1. In Cloudflare's **DNS** settings, click the orange cloud next to the domain so it turns grey (**DNS only**).
2. In TinyKeel, press **Enable HTTPS** on the site's settings and wait for the job to finish.
3. Turn the orange cloud back on.
4. In Cloudflare, set **SSL/TLS → Overview → encryption mode** to **Full (strict)**, so Cloudflare checks the certificate.

Step 1 is needed because Let's Encrypt checks the domain through Cloudflare, and with **Always Use HTTPS** on, Cloudflare redirects that check to HTTPS, which the server can't answer yet. If Always Use HTTPS is off, Enable HTTPS also works with the proxy on.

Avoid Cloudflare's **Flexible** mode: Cloudflare then talks to your server over plain HTTP, and once the site redirects to HTTPS, browsers loop between the two.

## Laravel behind HTTPS

If Laravel builds `http://` links behind the HTTPS redirect, trust the proxy headers or force the scheme, for example in `AppServiceProvider::boot()`:

```php
if (app()->environment('production')) {
    \Illuminate\Support\Facades\URL::forceScheme('https');
}
```

## The panel's own HTTPS

The panel can have a domain and certificate of its own. See [The panel's address](/docs/panel).
