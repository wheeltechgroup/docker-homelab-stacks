# Audiobookshelf

A self-hosted audiobook (and podcast) server: it scans your audiobook library, fetches covers and metadata, tracks listening progress per user, and plays through the web UI or the free iOS/Android apps — with offline downloads in the apps.

- **Image:** `ghcr.io/advplyr/audiobookshelf:latest`
- **Web UI:** `http://<your-host>:3333`
- **Upstream docs:** https://www.audiobookshelf.org

## Quick start

```bash
cp .env.example .env
# Put audiobooks under <MEDIA_PATH>/audiobooks — one folder per book works best
docker compose up -d
```

Open the web UI: the first visit asks you to **create the root (admin) account** — do it immediately. Then add a library pointing at `/audiobooks` and let the first scan run.

## Folder layout

Audiobookshelf is happiest with one folder per book, audio files inside:

```text
<MEDIA_PATH>/audiobooks/
├── Author Name/
│   └── Book Title/
│       ├── part01.mp3
│       └── part02.mp3
└── Another Author/
    └── Another Book.m4b
```

Single-file `.m4b` books, chapter files, and loose files also work — the scanner is forgiving — but the folder-per-book layout gives the cleanest matches.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Config + metadata under `$APPDATA_PATH/audiobookshelf` |
| `MEDIA_PATH` | `/opt/media` | Media root; the `audiobooks` subfolder is mounted as `/audiobooks` |
| `TZ` | `Etc/UTC` | Timezone |
| `AUDIOBOOKSHELF_PORT` | `3333` | Host port for the web UI |

**A note on permissions:** unlike most templates in this repo, Audiobookshelf's official image doesn't take `PUID`/`PGID` — the container runs as root, so files it creates (metadata, backups) will be root-owned on the host. That's normal for this image; just expect it when browsing the appdata folder from the host.

## Security notes

- Create the root account on first launch — an unclaimed instance can be claimed by anyone who reaches the port.
- Listening progress and libraries are per-user; give family members their own accounts instead of sharing the root login.
- The mobile apps work great over a VPN. If you expose Audiobookshelf to the internet, put it behind HTTPS and use strong passwords.

## Backup

Audiobookshelf has a built-in backup feature (Settings → Backups) covering its database. Also back up `$APPDATA_PATH/audiobookshelf` (config + metadata) from the host. Your audiobook files themselves live under `MEDIA_PATH` — back those up as you would any media.

## Updates

```bash
docker compose pull
docker compose up -d
```

The service carries a Watchtower opt-in label, so if you run the Watchtower template from this repo, Audiobookshelf updates automatically. Remove the label to update by hand instead.
