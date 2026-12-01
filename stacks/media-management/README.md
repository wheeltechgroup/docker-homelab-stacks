# Media Management Stack

Four services that manage and monitor a personal media library:

| Service | Purpose | Web UI |
| --- | --- | --- |
| **Radarr** | Organizes and manages a movie library | `http://<your-host>:7878` |
| **Sonarr** | Organizes and manages a TV library | `http://<your-host>:8989` |
| **Seerr** | Request portal — users browse and request movies/shows (successor to Overseerr/Jellyseerr) | `http://<your-host>:5055` |
| **Tautulli** | Statistics, history, and notifications for a Plex Media Server | `http://<your-host>:8181` |

This stack does **not** include a media server (Plex or Jellyfin) or a download client. Run those separately and connect them inside each app's settings. Only use these tools with media you own or otherwise have the right to use.

- **Images:** LinuxServer.io builds for Radarr/Sonarr (`lscr.io/linuxserver/...`), official images for Seerr (`ghcr.io/seerr-team/seerr`) and Tautulli (`ghcr.io/tautulli/tautulli`)
- **Upstream docs:** https://wiki.servarr.com (Radarr/Sonarr) · https://docs.seerr.dev · https://docs.tautulli.com

## Folder layout — read this first

Radarr and Sonarr both mount the **same** media root as `/data`. Inside it, use a layout like:

```text
<MEDIA_PATH>/
├── downloads/     # where your download client saves completed files
├── movies/        # movie library
└── tv/            # TV library
```

Mounting one shared root (instead of separate `/downloads`, `/movies`, `/tv` mounts) is what allows imports to use **hardlinks** — instant, no extra disk space — instead of slow copy-and-delete moves. In Radarr, set your root folder to `/data/movies`; in Sonarr, `/data/tv`; point both at your download client the same way.

## Quick start

```bash
cp .env.example .env
# Edit .env: APPDATA_PATH, MEDIA_PATH, PUID, PGID, TZ
mkdir -p "$MEDIA_PATH/downloads" "$MEDIA_PATH/movies" "$MEDIA_PATH/tv"   # use your real path
sudo chown -R 1000:1000 "$(grep APPDATA_PATH .env | cut -d= -f2)/seerr" 2>/dev/null || true
docker compose up -d
```

Then, in each web UI:

1. **Radarr / Sonarr** — set the root folders above, add your download client and indexers (many people manage indexers centrally with Prowlarr, which is not included here), and set up authentication under Settings → General.
2. **Seerr** — the setup wizard connects to your Plex or Jellyfin server and to Radarr/Sonarr. Inside Seerr, reach the other services in this stack at `http://radarr:7878` and `http://sonarr:8989` (same Compose network).
3. **Tautulli** — the setup wizard asks for your Plex server address and a Plex login/token.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Host folder for app configs: `radarr/`, `sonarr/`, `seerr/`, `tautulli/` |
| `MEDIA_PATH` | `/opt/media` | Your media root, mounted as `/data` in Radarr and Sonarr |
| `PUID` / `PGID` | `1000` | Owner of appdata/media (Radarr, Sonarr, Tautulli — **not** Seerr) |
| `TZ` | `Etc/UTC` | Timezone for all services |
| `RADARR_PORT` / `SONARR_PORT` / `SEERR_PORT` / `TAUTULLI_PORT` | `7878` / `8989` / `5055` / `8181` | Host ports for the web UIs |
| `SEERR_LOG_LEVEL` | `info` | `info` or `debug` |

**Seerr permissions:** Seerr always runs as UID 1000 (its `node` user) and ignores `PUID`/`PGID`. Its config folder (`$APPDATA_PATH/seerr`) must be writable by UID 1000 — `sudo chown -R 1000:1000 $APPDATA_PATH/seerr` — or the container will fail to save its settings.

## Security notes

- These are library-management tools with powerful file access. Keep the web UIs on your LAN or behind a VPN / authenticated reverse proxy — especially Seerr, which is often shared with friends and family. If you do share Seerr remotely, put it behind HTTPS and keep it updated.
- Enable authentication in Radarr and Sonarr (Settings → General → Security) even on a LAN.
- Each app generates its own API keys during setup. Those keys live in the app configs under `APPDATA_PATH` — treat that folder as sensitive and never share it.

## Backup

Back up `$APPDATA_PATH/radarr`, `sonarr`, `seerr`, and `tautulli` — settings, databases, request history, and watch statistics all live there. The media library itself (`MEDIA_PATH`) is your own data to back up as you see fit.

## Updates

```bash
docker compose pull
docker compose up -d
```

All four services carry the Watchtower opt-in label, so if you run the Watchtower template from this repo they will also update automatically. Remove a service's label to update that one by hand instead.
