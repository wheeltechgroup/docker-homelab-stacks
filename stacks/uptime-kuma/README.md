# Uptime Kuma

A self-hosted uptime monitor: it pings your services (HTTP, TCP ports, ping, DNS, Docker containers, and more) on an interval, alerts you when something goes down, and can publish a public status page.

- **Image:** `louislam/uptime-kuma:2`
- **Web UI:** `http://<your-host>:3001`
- **Upstream docs:** https://github.com/louislam/uptime-kuma

## Quick start

```bash
cp .env.example .env
docker compose up -d
```

Open the web UI and create your administrator account (you are prompted on first visit — do this immediately, before anyone else on your network does). Then add monitors for the services you care about: your NAS, router, Plex, Nextcloud, and so on.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | All data lives in `$APPDATA_PATH/uptime-kuma` |
| `TZ` | `Etc/UTC` | Timezone for timestamps and maintenance windows |
| `UPTIME_KUMA_PORT` | `3001` | Host port for the web UI |

## Security notes

- Create the admin account on first launch — until you do, anyone who can reach the port can claim it.
- Monitors can store credentials (basic-auth passwords, notification tokens for Telegram/Discord/email, API keys). That makes the appdata folder sensitive: back it up privately and don't share it.
- A public status page is a nice touch, but it advertises what you run and when it's down. Keep it on the LAN or behind a VPN unless you are comfortable with that.

## Backup

Back up `$APPDATA_PATH/uptime-kuma` — monitors, history, notifications, and users all live there.

## Updates

```bash
docker compose pull
docker compose up -d
```

The service carries a Watchtower opt-in label, so if you run the Watchtower template from this repo, Uptime Kuma updates automatically. Remove the label to update by hand instead.
