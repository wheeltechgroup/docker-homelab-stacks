# Homarr

A customizable dashboard / start page for your homelab: boards with app tiles, widgets (calendar, weather, downloads, media requests), and integrations for many of the other stacks in this repo.

- **Image:** `ghcr.io/homarr-labs/homarr:latest`
- **Web UI:** `http://<your-host>:7575`
- **Upstream docs:** https://homarr.dev

## Quick start

```bash
cp .env.example .env
# Generate the required encryption key and paste it into .env:
openssl rand -hex 32
docker compose up -d
```

Open the web UI and complete the onboarding — create the administrator account right away. Then build your board and add integrations.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Boards, users, and integration data live in `$APPDATA_PATH/homarr/appdata` |
| `TZ` | `Etc/UTC` | Timezone |
| `HOMARR_PORT` | `7575` | Host port for the web UI |
| `SECRET_ENCRYPTION_KEY` | *(placeholder — must generate)* | 64-hex-character key encrypting stored integration credentials |

**About the encryption key:** it encrypts the API keys and passwords of the integrations you connect. Generate it once, keep it in your `.env`, and back the `.env` up somewhere private — if the key changes, Homarr can no longer decrypt stored integration secrets and you'll have to re-enter them.

## Docker integration (optional)

Uncommenting the `/var/run/docker.sock` mount in the compose file lets Homarr show container status and start/stop containers from the dashboard. Be aware: access to the Docker socket is effectively **root access to the host**. Only enable it on a trusted LAN dashboard — never on an internet-exposed instance.

## Security notes

- Create the admin account during onboarding, immediately — an unclaimed dashboard can be claimed by anyone who reaches it.
- Homarr stores credentials for your other services. Treat its appdata and your `.env` as sensitive, and keep the dashboard on your LAN or behind a VPN / authenticated reverse proxy.

## Backup

Back up `$APPDATA_PATH/homarr/appdata` **and** your `.env` (the encryption key is needed to use the backed-up integration secrets).

## Updates

```bash
docker compose pull
docker compose up -d
```

The service carries a Watchtower opt-in label, so if you run the Watchtower template from this repo, Homarr updates automatically. Remove the label to update by hand instead.
