# Plex Media Server

Streams your personal movie, TV, and music library to Plex apps on your TV, phone, and browser.

- **Image:** `lscr.io/linuxserver/plex:latest`
- **Web UI:** `http://<your-host>:32400/web`
- **Upstream docs:** https://support.plex.tv · https://docs.linuxserver.io/images/docker-plex

## Quick start

```bash
cp .env.example .env
# Edit .env: APPDATA_PATH, MEDIA_PATH, PUID, PGID, TZ
docker compose up -d
```

Open the web UI **from a browser on the same network** and sign in with your Plex account to claim the server, then add libraries pointing at folders inside `/data` (for example `/data/movies`, `/data/tv`).

Running Plex on a headless host you can't browse from locally? Get a short-lived claim token from https://www.plex.tv/claim, put it in `.env` as `PLEX_CLAIM`, and uncomment the `PLEX_CLAIM` line in the compose file for the first start. Remove it afterwards.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Plex config/database lives in `$APPDATA_PATH/plex` |
| `MEDIA_PATH` | `/opt/media` | Your media library, mounted as `/data` |
| `PUID` / `PGID` | `1000` | Owner of appdata and media |
| `TZ` | `Etc/UTC` | Timezone |
| `PLEX_CLAIM` | *(unset)* | Optional one-time claim token (see above) |

## Why host networking?

Plex relies on network discovery (GDM) and several auxiliary ports. Host networking is the setup Plex and LinuxServer recommend for Docker — it avoids a long, fragile list of published ports. The trade-off: Plex binds directly on the host, so there is no `ports:` section to change. The main port is **32400**.

## Hardware transcoding (optional)

If the host has an Intel CPU with Quick Sync and you have a Plex Pass, uncomment the `devices:` block in the compose file to pass `/dev/dri` into the container, then enable hardware transcoding in Plex Settings → Transcoder.

## Security notes

- Sign in and claim the server immediately — an unclaimed Plex server on your network can be claimed by anyone who can reach it.
- Remote Access (Settings → Remote Access) publishes your server through your router. Only enable it if you understand that it makes the Plex login page reachable from the internet; keep Plex updated.
- If Plex should never delete or move files, add `:ro` to the media mount in the compose file.

## Backup

Back up `$APPDATA_PATH/plex` — it holds the library database, metadata, and watch history. (The optional transcode folder does not need backing up.)

## Updates

```bash
docker compose pull
docker compose up -d
```

The service carries a Watchtower opt-in label, so if you run the Watchtower template from this repo, Plex updates automatically. Remove the label to update by hand instead.
