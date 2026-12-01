# Portainer CE

A web UI for managing a Docker host: containers, images, volumes, networks, and Compose stacks.

- **Image:** `portainer/portainer-ce:lts` (Community Edition, LTS channel)
- **Web UI:** `https://<your-host>:9443` (self-signed certificate on first run — your browser will warn; that is expected on a LAN)
- **Upstream docs:** https://docs.portainer.io

## Quick start

```bash
cp .env.example .env
# Edit .env if you want a different timezone or host port
docker compose up -d
```

Open the UI **within a few minutes of first launch** and create the administrator account — Portainer times out initial setup for security, and you will need to restart the container (`docker compose restart`) if it expires.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `TZ` | `Etc/UTC` | Container timezone |
| `PORTAINER_HTTPS_PORT` | `9443` | Host port for the web UI |
| `PORTAINER_EDGE_PORT` | `8000` | Edge Agent tunnel port (disabled unless uncommented in the compose file) |

Data is stored in the named Docker volume `portainer_data`, mounted at `/data` in the container.

## Security notes

- Portainer mounts `/var/run/docker.sock`. **That is effectively root access to the host.** Anyone who can log in to Portainer controls your Docker host.
- Never expose Portainer directly to the internet. Keep it on your LAN, or reach it through a VPN / authenticated reverse proxy.
- Create a strong admin password at first launch and consider creating a non-admin account for everyday use.

## Backup

Back up the `portainer_data` volume (it holds Portainer's database, users, and settings), or use Portainer's built-in backup under **Settings → General**.

## Updates

The compose file uses the `lts` tag. Update with:

```bash
docker compose pull
docker compose up -d
```

The service carries a Watchtower opt-in label; if you run the Watchtower template from this repo, Portainer will also update automatically. Remove the label in `docker-compose.yml` if you prefer to update Portainer only by hand.
