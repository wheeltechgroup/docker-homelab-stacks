# Gluetun VPN Download Stack

A torrent client that can **only** reach the internet through a VPN tunnel: [Gluetun](https://github.com/qdm12/gluetun) provides the tunnel (with a built-in kill switch), and qBittorrent shares Gluetun's network instead of having its own.

- **Images:** `qmcgaw/gluetun:latest`, `lscr.io/linuxserver/qbittorrent:latest`
- **Web UI:** `http://<your-host>:8080` (qBittorrent, reached through the Gluetun container)
- **Upstream docs:** https://github.com/qdm12/gluetun-wiki (provider setup, advanced options)

## How it works

- Gluetun connects to your VPN provider (WireGuard or OpenVPN) and puts a firewall around the tunnel: traffic that isn't going through the VPN is blocked.
- qBittorrent uses `network_mode: service:gluetun` — it has no network of its own, so the tunnel is its *only* way out. If the VPN drops, qBittorrent goes silent instead of leaking onto your real connection.
- Because of that, **all ports are published on the Gluetun service** (Web UI + peer port). Adding `ports:` to qBittorrent would do nothing; giving it its own network would defeat the point.

## Quick start

```bash
cp .env.example .env
chmod 600 .env
# Edit .env: VPN_SERVICE_PROVIDER, VPN_TYPE, and your WireGuard private key
# (or OpenVPN credentials). Gluetun's wiki has per-provider instructions.
docker compose up -d
docker logs gluetun   # look for the connected server and its public IP
```

Then open the qBittorrent Web UI. On first start qBittorrent prints a temporary password in its own log (`docker logs qbittorrent`) — log in as `admin` and change the credentials immediately. Set the default save path to `/data/downloads` so the [media management stack](../media-management/) can import from the same shared `/data` mount.

## ✅ Verify before you download anything

A VPN stack you haven't verified is just a hope. Do both checks:

1. **Exit IP check** — Gluetun's log prints the VPN server's public IP on connect. Confirm it's your provider's, not your home IP (compare with what a browser shows for "what is my IP" *outside* the VPN — they must differ). You can also open `http://<your-host>:8080` and use qBittorrent's status bar connection info.
2. **Kill-switch test** — with a test torrent running, `docker stop gluetun`. qBittorrent should lose all connectivity (its network *is* Gluetun). Restart with `docker start gluetun` and watch connectivity return through the tunnel only.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `VPN_SERVICE_PROVIDER` | *(must set)* | Provider name in Gluetun's format (see its wiki) |
| `VPN_TYPE` | `wireguard` | `wireguard` or `openvpn` |
| `WIREGUARD_PRIVATE_KEY` | *(placeholder — must set for WireGuard)* | Your provider-issued WireGuard private key (secret) |
| `OPENVPN_USER` / `OPENVPN_PASSWORD` | *(empty)* | OpenVPN credentials (secrets) |
| `SERVER_COUNTRIES` | *(empty)* | Optional server country filter |
| `APPDATA_PATH` | `/opt/appdata` | Gluetun + qBittorrent config |
| `MEDIA_PATH` | `/opt/media` | Media root mounted as `/data`; downloads in `/data/downloads` |
| `PUID` / `PGID` | `1000` | Owner of appdata and media |
| `QBITTORRENT_WEBUI_PORT` | `8080` | Web UI port — conflicts with the Nextcloud template's default; change one if you run both |
| `TORRENTING_PORT` | `6881` | Peer port (TCP + UDP) |

**Port forwarding:** for connectable incoming peer connections through the VPN, your provider must support port forwarding and Gluetun must be configured for it (`VPN_PORT_FORWARDING=on` and provider-specific settings — see the Gluetun wiki). The forwarded port changes; qBittorrent's listening port must match it. This is provider-specific enough that it's deliberately left to the wiki.

## Security notes

- Your VPN credentials (WireGuard private key / OpenVPN password) are real secrets. They belong only in your `.env`: `chmod 600 .env`, never commit it, never paste it into an issue or screenshot.
- Keep the Web UI on your LAN or behind a VPN / authenticated reverse proxy — never port-forward it to the internet.
- Gluetun needs `NET_ADMIN` and `/dev/net/tun` — that's inherent to running a VPN client in Docker. It does not need the Docker socket.
- Only download content you own or otherwise have the right to download.

## Backup

Back up `$APPDATA_PATH/qbittorrent` (settings + torrent state) and your `.env` (privately). Gluetun's own folder holds little of value beyond its config.

## Updates

```bash
docker compose pull
docker compose up -d
```

Both services carry the Watchtower opt-in label. One caution: after a Gluetun update, re-run the exit-IP check above — VPN stacks deserve a 30-second verification after changes.
