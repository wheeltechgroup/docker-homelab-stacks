# Immich

A self-hosted photo and video backup and management platform — a private alternative to Google Photos / iCloud Photos, with mobile auto-upload apps, facial recognition, and smart search powered by local machine learning.

- **Images:** official `ghcr.io/immich-app/immich-server` + `immich-machine-learning`, Immich's own Postgres image, and Valkey
- **Web UI:** `http://<your-host>:2283`
- **Upstream docs:** https://docs.immich.app — this template follows the official Docker Compose layout

## Quick start

```bash
cp .env.example .env
# Edit .env — most importantly:
#   1. Set UPLOAD_LOCATION and DB_DATA_LOCATION to your real folders
#   2. Replace DB_PASSWORD with a long random value (e.g. openssl rand -hex 32)
docker compose up -d
```

Open the web UI and create the first account — it becomes the administrator. Then install the Immich mobile app, sign in to your server, and enable backup.

## What runs

| Service | Role |
| --- | --- |
| `immich-server` | The web app and API (the only published port, 2283) |
| `immich-machine-learning` | Face detection, smart search, thumbnails intelligence (CPU-heavy on first import) |
| `database` | PostgreSQL with vector extensions — **must stay matched to the Immich release** (see Updates) |
| `redis` | Valkey cache/queue |

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `UPLOAD_LOCATION` | `/opt/appdata/immich/library` | Where uploaded photos/videos are stored |
| `DB_DATA_LOCATION` | `/opt/appdata/immich/postgres` | Database storage — **use an SSD** |
| `DB_PASSWORD` | *(placeholder — must change)* | Database password; only ever lives in your real `.env` |
| `DB_USERNAME` / `DB_DATABASE_NAME` | `postgres` / `immich` | Database credentials |
| `TZ` | `Etc/UTC` | Timezone |
| `IMMICH_PORT` | `2283` | Host port for the web UI |
| `IMMICH_VERSION` | `release` | `release` tracks current stable; pin an exact version (e.g. `v3.4.1`) for controlled updates |

## Updates — read this before your first one

Immich is the one stack in this repo where automatic updates are a bad idea:

- Server, machine-learning, and database images are released as a **matched set**. Releases sometimes include breaking changes that need a specific upgrade path.
- These services deliberately do **not** carry a Watchtower label.
- To update: read the release notes for the version you are moving to, back up (below), set `IMMICH_VERSION` in `.env` to the new version, compare the `database` image tag in `docker-compose.yml` against the official compose file from that release and update it if it changed, then:

```bash
docker compose pull
docker compose up -d
```

## Performance notes

- The first import of a large library is the heavy part: thumbnail generation, face detection, and smart-search indexing can keep a CPU busy for hours or days. Let it finish before judging performance.
- Hardware acceleration for transcoding and machine learning (Intel Quick Sync, NVIDIA, etc.) is supported via the official `hwaccel` compose extensions — see the upstream docs rather than guessing; the exact setup depends on your hardware.

## Security notes

- Immich holds your photo library. Keep it on your LAN or behind a VPN / HTTPS reverse proxy with strong passwords; enable two-factor authentication for the admin account.
- `DB_PASSWORD` is a real secret. It belongs only in your `.env` (which is git-ignored) — never in the compose file, a screenshot, or an issue report.

## Backup

Back up **both** of these, together:

1. `UPLOAD_LOCATION` — the actual photos/videos and generated thumbnails
2. The database — use Immich's built-in backup feature (Administration → Backups) or dump Postgres from the `database` container; a file-level copy of `DB_DATA_LOCATION` taken while the stack is stopped also works

Test a restore before you trust the backup.
