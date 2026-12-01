# Calibre-Web Automated (CWA)

A web front-end for a Calibre ebook library — browse, download, and read your ebooks from any browser, sync to Kobo e-readers, and serve books over OPDS — with automation the original Calibre-Web doesn't have: drop book files into an ingest folder and CWA imports, converts, and enriches them automatically.

- **Image:** `crocodilestick/calibre-web-automated:latest`
- **Web UI:** `http://<your-host>:8083`
- **Upstream docs:** https://github.com/crocodilestick/Calibre-Web-Automated

## Quick start

```bash
cp .env.example .env
# Edit .env: APPDATA_PATH, LIBRARY_PATH, PUID, PGID, TZ
docker compose up -d
```

Open the web UI and log in with the default administrator account — **`admin` / `admin123`** — then **change that password immediately** (top-right menu → your account). If `LIBRARY_PATH` was empty, CWA creates a fresh library for you; if it points at an existing Calibre library, CWA uses it as-is.

## Adding books

Drop ebook files (EPUB, MOBI, AZW3, PDF, and many more) into the ingest folder (`$APPDATA_PATH/calibre-web-automated/ingest`). CWA watches it, imports each book into the library, converts formats and fixes covers/metadata per your CWA settings.

⚠️ **Ingest files are deleted after processing.** The ingest folder is a conveyor belt, not a shelf — the imported copy lives in the library. Never drop your *only* copy of a file there.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Config in `$APPDATA_PATH/calibre-web-automated`, ingest folder alongside it |
| `LIBRARY_PATH` | `/opt/library` | Your Calibre library (metadata.db + book files) |
| `PUID` / `PGID` | `1000` | Owner of appdata and library |
| `TZ` | `Etc/UTC` | Timezone |
| `CWA_PORT` | `8083` | Host port for the web UI |

**Storage note:** Calibre's database is SQLite. Keep `LIBRARY_PATH` on a local disk (or a VM/NAS-local volume) — running it over NFS/SMB network shares is a known source of database corruption.

## Security notes

- Change the default `admin123` password on first login — until you do, anyone who can reach the port controls the library and its user accounts.
- CWA supports multiple users with per-user permissions; only enable features like uploads and OPDS for accounts that need them.
- For reading on the go, reach it through a VPN or an authenticated HTTPS reverse proxy rather than exposing the plain port to the internet.

## Backup

Back up **both**:

1. `LIBRARY_PATH` — the books and `metadata.db` (the library itself)
2. `$APPDATA_PATH/calibre-web-automated` — CWA/Calibre-Web config and user accounts

## Updates

```bash
docker compose pull
docker compose up -d
```

The service carries a Watchtower opt-in label, so if you run the Watchtower template from this repo, CWA updates automatically. Remove the label to update by hand instead.
