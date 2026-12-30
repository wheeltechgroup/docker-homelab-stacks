# Docker Homelab Stacks

Generic, ready-to-adapt Docker Compose templates for common homelab services, published by [Wheel Tech Group](https://wheeltechgroup.us). These are **templates, not anyone's production configuration** — every path, port, and setting is a variable or a placeholder for you to set.

New to self-hosting? Start with the free [Self-Hosted Exit Checklist](https://wheeltechgroup.us/checklist.html) — what to replace first, safe setup order, and the backup rules to follow before cancelling any subscription.

Homelab & self-hosting tips:

[![Instagram @wheeltechgroup](https://img.shields.io/badge/Instagram-%40wheeltechgroup-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/wheeltechgroup/) [![YouTube @WheelTechGroup](https://img.shields.io/badge/YouTube-%40WheelTechGroup-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@WheelTechGroup) [![Pinterest @wheeltechgroup](https://img.shields.io/badge/Pinterest-%40wheeltechgroup-BD081C?logo=pinterest&logoColor=white)](https://www.pinterest.com/wheeltechgroup/)

Kits and templates in our [Etsy shop](https://www.etsy.com/shop/WheelTechGroup).

## Stacks included

| Stack | What it does | Web UI port (default) |
| --- | --- | --- |
| [Portainer](stacks/portainer/) | Web UI for managing Docker containers, images, volumes, and stacks | 9443 (HTTPS) |
| [UpSnap](stacks/upsnap/) | Wake-on-LAN dashboard for waking, pinging, and shutting down devices on your network | 8090 |
| [Watchtower](stacks/watchtower/) | Automatically updates containers you explicitly opt in with a label | — (no UI) |
| [Media Management](stacks/media-management/) | Radarr (movies), Sonarr (TV), Seerr (requests), and Tautulli (Plex statistics) in one stack | 7878 / 8989 / 5055 / 8181 |
| [Plex](stacks/plex/) | Plex Media Server (LinuxServer image, host networking) | 32400 |
| [Nextcloud](stacks/nextcloud/) | Private file sync and sharing — Nextcloud with PostgreSQL, Redis, and a cron container | 8080 |
| [Immich](stacks/immich/) | Self-hosted photo/video backup and management (server, machine learning, Postgres, Valkey) | 2283 |
| [Prowlarr](stacks/prowlarr/) | Indexer manager that syncs torrent/Usenet indexers into Radarr and Sonarr | 9696 |
| [qBittorrent](stacks/qbittorrent/) | Torrent client with a web UI, downloads aligned with the media stack layout | 8080 |
| [Uptime Kuma](stacks/uptime-kuma/) | Uptime monitoring, alerts, and status pages for your services | 3001 |
| [Homarr](stacks/homarr/) | Customizable homelab dashboard / start page with integrations | 7575 |
| [Gluetun VPN](stacks/gluetun-vpn/) | VPN gateway with kill switch (Gluetun) + qBittorrent routed through it | 8080 |
| [Transmission VPN](stacks/transmission-vpn/) | Transmission torrent client with built-in OpenVPN, all-in-one | 9091 |
| [Autoheal](stacks/autoheal/) | Automatically restarts containers whose healthcheck turns unhealthy (opt-in by label) | — (no UI) |
| [Calibre-Web Automated](stacks/calibre-web-automated/) | Ebook library with automatic ingest and conversion (Calibre-Web + Calibre) | 8083 |
| [Audiobookshelf](stacks/audiobookshelf/) | Audiobook and podcast server with mobile apps and progress tracking | 3333 |
| [Home Assistant](stacks/home-assistant/) | Local home-automation hub — devices, automations, and dashboards (Container install, host networking, no add-on store) | 8123 |
| [Voice Assistant](stacks/voice-assistant/) | Fully local wake word, speech-to-text, and text-to-speech for Home Assistant Assist (Whisper + Piper + openWakeWord via Wyoming, no cloud, no API keys) | — (Wyoming 10300 / 10200 / 10400, localhost by default) |
| [Tailscale](stacks/tailscale/) | Mesh VPN remote access — subnet router to reach your LAN and apps from anywhere, no port forwarding (split tunnel by default) | — (no UI) |

Most services carry the Watchtower opt-in label and update automatically if you run the Watchtower stack. **Nextcloud, Immich, and Home Assistant are the deliberate exceptions** — no label, because they need version-aware manual upgrades. Their READMEs explain why.

More stacks may be added over time.

## Before you start

You need:

- A Linux host (a NAS, mini-PC, Raspberry Pi, or VM all work) with Docker Engine and the Docker Compose plugin installed
- A user ID / group ID that owns your appdata and media folders — find yours with `id`
- A place to store application data (the examples use `/opt/appdata` — change it to wherever you keep yours)

## Quick start (any stack)

```bash
cd stacks/<stack-name>
cp .env.example .env
# Edit .env and set your own paths, IDs, timezone, and ports
docker compose up -d
```

Then open the stack's web UI at `http://<your-host>:<port>` (Portainer uses `https://`).

## Conventions used in every stack

- **Nothing personal is hardcoded.** Paths, user/group IDs, timezone, and host ports all come from the stack's `.env` file.
- `APPDATA_PATH` — where application configuration/data lives on your host (example: `/opt/appdata`)
- `PUID` / `PGID` — the user/group the containers should run as (not applicable to Seerr, which always runs as UID 1000, to Home Assistant and Voice Assistant, whose images ignore them, or to Tailscale, which runs as root for `NET_ADMIN` — see their READMEs)
- `TZ` — your timezone (example: `America/New_York`)
- `restart: unless-stopped` on every service
- Services include the label `com.centurylinklabs.watchtower.enable=true`. If you run the Watchtower template in its default opt-in mode, labeled containers update automatically. **Remove the label from any service you do not want auto-updated.**
- Image tags use `latest` (or a major-version pin where the upstream project recommends one) so Watchtower-style updates work. If you prefer pinned versions, replace the tag and update manually.

## Security notes — read this

- Several of these tools are powerful. **Portainer and Watchtower mount the Docker socket, which is effectively root access to the host.** Only run them on a trusted network, never expose them directly to the internet, and put a properly secured reverse proxy or VPN in front of any remote access (the [Tailscale stack](stacks/tailscale/) is one way).
- The default port bindings publish on all host interfaces so the templates work out of the box on a LAN. If your host is not on a trusted network, bind ports to localhost instead (for example `127.0.0.1:7878:7878`) and access them through a reverse proxy or VPN.
- UpSnap uses host networking because Wake-on-LAN broadcasts require it. Keep it on your LAN only.
- Never commit a real `.env` file or any file containing passwords, API keys, or tokens. The included `.gitignore` already excludes `.env`.
- Change default credentials and enable authentication in each app immediately after first launch.

## Support

These templates are provided as-is, with no guarantee of support. If you find a problem with a template itself, GitHub Issues are welcome. If you'd like hands-on help setting up or reviewing your own Docker / self-hosted environment, Wheel Tech Group offers remote project-based consulting — see [wheeltechgroup.us](https://wheeltechgroup.us) or email **sales@wheeltechgroup.us**.

## License

MIT — see [LICENSE](LICENSE). Use them, modify them, share them.

The MIT license applies only to the templates and documentation in this repository. The container images these templates reference are third-party projects, published and licensed separately by their respective creators; this repository does not distribute them.
