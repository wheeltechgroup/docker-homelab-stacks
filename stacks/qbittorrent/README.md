# qBittorrent

The qBittorrent torrent client with its built-in web UI, pre-wired to download into the shared media folder layout used by the [media management stack](../media-management/).

- **Image:** `lscr.io/linuxserver/qbittorrent:latest`
- **Web UI:** `http://<your-host>:8080`
- **Upstream docs:** https://www.qbittorrent.org · https://docs.linuxserver.io/images/docker-qbittorrent

## Quick start

```bash
cp .env.example .env
docker compose up -d
docker logs qbittorrent   # <-- read the temporary password printed here
```

On first start, qBittorrent generates a **temporary Web UI password** and prints it in the container log (the username is `admin`). Log in with it and **change the username and password immediately** under Tools → Options → Web UI.

Then set the default save path to `/data/downloads` (Tools → Options → Downloads) so Radarr/Sonarr can import completed downloads from the same shared `/data` mount — that's what makes hardlinked imports work (see the media management README).

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Config lives in `$APPDATA_PATH/qbittorrent` |
| `MEDIA_PATH` | `/opt/media` | Media root, mounted as `/data`; downloads go in `/data/downloads` |
| `PUID` / `PGID` | `1000` | Owner of appdata and media |
| `TZ` | `Etc/UTC` | Timezone |
| `QBITTORRENT_WEBUI_PORT` | `8080` | Web UI port — **conflicts with the Nextcloud template's default 8080**; change one if you run both |
| `TORRENTING_PORT` | `6881` | Peer port (TCP + UDP) |

## ⚠️ VPN — read this first

**This template does not route traffic through a VPN.** Torrent traffic is visible to your internet provider, and your public IP address is visible to every peer in a swarm. Most people who run a torrent client at home route it through a VPN service with a kill switch, so traffic stops if the VPN drops.

For a VPN-routed setup, use one of this repo's VPN stacks instead: [Gluetun VPN](../gluetun-vpn/) (a VPN gateway with this same client routed through it) or [Transmission VPN](../transmission-vpn/) (Transmission with built-in OpenVPN). Whichever route you take, verify the exit IP from inside the client before downloading anything. And only download content you own or otherwise have the right to download.

## Security notes

- Change the temporary Web UI password on first login — until you do, anyone who can reach the port and read the container log owns the client.
- Keep the Web UI on your LAN or behind a VPN / authenticated reverse proxy. Do not port-forward the Web UI to the internet. (The *torrenting* port is the one you may choose to forward for connectability — that's a different port and a different risk decision.)

## Backup

Back up `$APPDATA_PATH/qbittorrent` — settings, categories, and the state of your torrents live there. The downloaded files themselves are under `MEDIA_PATH`.

## Updates

```bash
docker compose pull
docker compose up -d
```

The service carries a Watchtower opt-in label, so if you run the Watchtower template from this repo, qBittorrent updates automatically. Remove the label to update by hand instead.
