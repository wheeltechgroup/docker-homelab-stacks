# Nextcloud

Your own private cloud for file sync and sharing, calendars, contacts, and more — with desktop and mobile clients.

- **Images:** official `nextcloud:apache`, `postgres:17-alpine`, `redis:7-alpine`
- **Web UI:** `http://<your-host>:8080`
- **Upstream docs:** https://docs.nextcloud.com · https://github.com/nextcloud/docker

## What runs

| Service | Role |
| --- | --- |
| `app` | Nextcloud itself (Apache + PHP) — the only published port |
| `db` | PostgreSQL database (users, shares, file metadata) |
| `redis` | Transactional file locking and cache (internal only) |
| `cron` | Runs Nextcloud background jobs on schedule — previews, cleanup, federation tasks |

## Quick start

```bash
cp .env.example .env
chmod 600 .env
# Edit .env — you MUST:
#   1. Replace POSTGRES_PASSWORD and NEXTCLOUD_ADMIN_PASSWORD with long
#      random values (e.g. openssl rand -hex 32 each)
#   2. Set NEXTCLOUD_TRUSTED_DOMAINS to the IP/hostname you will browse to
docker compose up -d
```

Open the web UI and log in with the admin account from `.env`. The database and admin account are created on first start only — changing those `.env` values later does not change the existing install.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Nextcloud files in `$APPDATA_PATH/nextcloud/html`, database in `.../nextcloud/db` |
| `NEXTCLOUD_PORT` | `8080` | Host port for the web UI |
| `POSTGRES_PASSWORD` | *(placeholder — must change)* | Database password (secret) |
| `NEXTCLOUD_ADMIN_PASSWORD` | *(placeholder — must change)* | Initial admin password (secret) |
| `NEXTCLOUD_ADMIN_USER` | `admin` | Initial admin username |
| `NEXTCLOUD_TRUSTED_DOMAINS` | `localhost` | Space-separated hostnames/IPs allowed to access Nextcloud |
| `POSTGRES_DB` / `POSTGRES_USER` | `nextcloud` | Database name/user |
| `PHP_MEMORY_LIMIT` / `PHP_UPLOAD_LIMIT` | `512M` / `2G` | PHP tuning |

User files live inside the html folder (`$APPDATA_PATH/nextcloud/html/data`). If you want user data on a different disk, mount that folder's `data` subfolder separately — see the upstream docs for the supported layout.

## Updates — deliberately, not automatically

Nextcloud upgrades **one major version at a time**, and pulling an image that jumps several versions can leave the instance unable to start. That's why this stack has no Watchtower label:

1. Back up (below).
2. Check the Nextcloud release notes for the next major version.
3. `docker compose pull && docker compose up -d`, then open the web UI and let the upgrade finish.
4. Repeat per major version if you are several behind.

For the same reason, consider pinning the `app`/`cron` image to a major version tag (for example `nextcloud:32-apache`) instead of the floating `nextcloud:apache` tag, and bumping the pin yourself at upgrade time.

## Security notes

- Nextcloud is usually the service people most want to reach from outside the house. If you do, put it behind an HTTPS reverse proxy, use a real domain (add it to `NEXTCLOUD_TRUSTED_DOMAINS`), enable two-factor authentication, and keep it updated. Do not expose the plain-HTTP port directly to the internet.
- The two passwords in `.env` are real secrets: `chmod 600 .env`, never commit it, never paste it into an issue or screenshot.
- PostgreSQL and Redis publish no ports — they are reachable only from inside this stack's Docker network. Keep it that way.

## Backup

A restorable Nextcloud backup needs all three, taken consistently (ideally with the stack stopped or in maintenance mode):

1. `$APPDATA_PATH/nextcloud/html` — config, apps, and user files
2. A database dump: `docker exec nextcloud_db pg_dump -U nextcloud nextcloud > nextcloud-db.sql`
3. Your `.env` (stored somewhere safe and private)

Test restoring before you rely on it.
