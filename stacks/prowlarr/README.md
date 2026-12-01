# Prowlarr

An indexer manager for the *arr family: add your torrent and Usenet indexers in Prowlarr once, and it syncs them — with their categories, rate limits, and credentials — into Radarr, Sonarr, and other supported apps automatically.

- **Image:** `lscr.io/linuxserver/prowlarr:latest`
- **Web UI:** `http://<your-host>:9696`
- **Upstream docs:** https://wiki.servarr.com/prowlarr

## Quick start

```bash
cp .env.example .env
docker compose up -d
```

Open the web UI, set up authentication when prompted (Settings → General → Security), then:

1. **Settings → Indexers** — add the indexers you use.
2. **Settings → Apps** — add Radarr and Sonarr (from the [media management stack](../media-management/)) with their API keys, found in each app under Settings → General. If Prowlarr and the *arr apps share a Docker network you can reach them by container name (`http://radarr:7878`, `http://sonarr:8989`); otherwise use the host IP and port.
3. Prowlarr pushes the indexers into both apps — test the connection from the Apps page.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Config and indexer definitions live in `$APPDATA_PATH/prowlarr` |
| `PUID` / `PGID` | `1000` | Owner of appdata |
| `TZ` | `Etc/UTC` | Timezone |
| `PROWLARR_PORT` | `9696` | Host port for the web UI |

## Security notes

- Enable authentication on first setup — Prowlarr holds the API keys and credentials for your indexers and your *arr apps.
- That also makes the config folder sensitive: `$APPDATA_PATH/prowlarr` contains indexer credentials and app API keys. Back it up privately, never share it.
- Keep Prowlarr on your LAN or behind a VPN / authenticated reverse proxy. It does not need to be reachable from the internet.

## Backup

Back up `$APPDATA_PATH/prowlarr` — indexer definitions, credentials, and app connections live there.

## Updates

```bash
docker compose pull
docker compose up -d
```

The service carries a Watchtower opt-in label, so if you run the Watchtower template from this repo, Prowlarr updates automatically. Remove the label to update by hand instead.
