# Freelance Radar

A Telegram bot that monitors public freelance listings and sends new projects to a private chat. A Cloudflare Worker checks the sources every five minutes, even when my computer is off.

## How it works

1. A scheduled Worker fetches listings from the connected sources.
2. A Durable Object stores seen listings and the delivery queue. The first successful scan records existing listings, so setup does not flood the chat.
3. For each new listing, the bot sends the title, the budget when available, and a link to the original post. If Telegram rate-limits delivery, the queue waits before trying again.

The bot can also show the latest listings in chat. Source coverage varies with the availability of public feeds and pages.

**Stack:** JavaScript, Cloudflare Workers, Durable Objects, Telegram Bot API.

This repository contains the [GitHub Actions runner](.github/workflows/freelance-radar.yml) from an earlier deployment. The five-minute cloud deployment uses Cloudflare Workers. The bot implementation is kept in a private repository.
