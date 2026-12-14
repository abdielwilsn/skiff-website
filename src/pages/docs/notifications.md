---
layout: ../../layouts/DocsLayout.astro
title: Notifications
description: Get told by email, Slack, Discord, Telegram or a webhook when a deploy fails, the disk fills up or a process stops.
---

> New in TinyKeel v0.4.9.

The **Notifications** page tells TinyKeel where to reach you, and about what. Nothing is sent until you set up at least one place.

## Where they go

Use one or several:

- **Email**, through any SMTP service (Postmark, Resend, Mailgun, Amazon SES, or your mail provider's SMTP server). Port 587 uses STARTTLS, 465 uses TLS; TinyKeel never sends the password without encryption.
- **Slack**: an [incoming webhook](https://api.slack.com/messaging/webhooks) URL for the channel.
- **Discord**: in the channel's settings, **Integrations → Webhooks → New webhook → Copy webhook URL**.
- **Telegram**: create a bot with [@BotFather](https://t.me/BotFather), send it a message, and enter the bot's token and your chat ID (find it with [@userinfobot](https://t.me/userinfobot); a group's ID starts with `-100`).
- **Webhook**: any URL that accepts a JSON `POST`, for ntfy, Zapier, n8n or your own code:

```json
{
  "event": "deploy_failed",
  "level": "err",
  "title": "Deploy failed: app.example.com",
  "body": "Error: deploy script: exit status 1",
  "detail": "…the end of the job's log…",
  "link": "https://panel.example.com/jobs/42",
  "server": "panel.example.com",
  "time": "2026-12-01T10:00:00Z"
}
```

**Save & send a test** checks every place at once. Saved passwords, tokens and webhook URLs show as dots on the page and are never sent back to the browser; leave them as they are to keep them, or clear a field to stop sending there.

## What they're about

| Notification | On by default |
|---|---|
| A deploy fails, with the end of its log | Yes |
| A deploy succeeds | No |
| A backup fails | Yes |
| Another job fails: installs, HTTPS, commands | Yes |
| Server trouble: the disk is 85% full, memory is 90% used for 5 minutes, or a service (Nginx, PHP-FPM, MySQL…) or site process (app, worker, daemon) stops; and when it recovers | Yes |
| A certificate expires within 14 days, which means renewing it has been failing | Yes |
| Someone logs in to the panel, with their IP address | No |

Server trouble is checked every minute, and reported once when it has lasted two checks, then again when it's over.

Notifications link to the job or page they're about once the panel has its [own HTTPS address](/docs/panel).
