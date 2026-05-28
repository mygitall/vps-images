# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

GPT-Image2 Prompt Gallery — a PHP + React SPA for browsing, copying, and generating images using GPT-Image2 prompts. Deployed on a Vultr VPS with Baota (宝塔) panel at `https://shangdy.duckdns.org`.

## Architecture

```
index.php                  → SPA entry: if not installed → /install/, else serves dist/index.html
dist/                      → React frontend build (Vite), deployed as-is
api/                       → PHP API (vanilla, no framework) + JS helpers for Supabase
images20/                  → Legacy admin backend (DB connection, config, user management)
install/                   → Web-based setup wizard (writes .env + database)
```

- **Frontend routing**: Nginx `try_files` passes all non-file requests to `index.php`, which outputs the SPA shell
- **API routing**: Clean URLs (`/api/auth`, `/api/generate-image`) → PHP files via Nginx location rules (Apache uses `.htaccess` mod_rewrite)
- **Auth**: Google OAuth through Supabase (`api/_lib/supabase.js`)
- **Image generation**: Calls `https://api.tokln.com/` via `api/generate-image.php`
- **Billing**: Stripe integration in `api/billing/`
- **Database**: MariaDB accessed through `images20/db.php` (PDO)

## Environment

`.env` at project root contains: `DB_*`, `API_KEY`, `API_BASE_URL`, `APP_URL`. Never commit this file.

## Server Stack

- Ubuntu 24.04, Nginx 1.26, PHP 8.1 (FPM), MariaDB 10.11
- Baota panel at `https://shangdy.duckdns.org:34081/8482e95f`
- SSH on port 22222 (key-only auth)
- SSL via Let's Encrypt (certbot), auto-renewal cron
- PHP socket: `/tmp/php-cgi-81.sock`
- Nginx config: `/www/server/panel/vhost/nginx/shangdy.duckdns.org.conf`
- Web root: `/www/wwwroot/shangdy.duckdns.org`

## Key Configuration Details

- **PHP timeout**: `max_execution_time = 180` (for slow image generation API calls)
- **Nginx timeout**: `fastcgi_read_timeout 180s`
- **CORS**: Handled by `api/_lib/helpers.php` — origin-aware, matches `APP_URL` or current Host
- **Static files**: `cases.json` and `style-library.json` are large JSON bundles served from `dist/` via dedicated location rules
- **Sensitive file protection**: `.env`, `.git`, `.htaccess` blocked by Nginx
