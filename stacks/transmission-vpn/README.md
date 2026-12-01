# Transmission + OpenVPN (all-in-one)

The classic single-container approach: [haugene/transmission-openvpn](https://github.com/haugene/docker-transmission-openvpn) bundles the Transmission torrent client and an OpenVPN client in one image, with a kill switch — if the tunnel drops, Transmission loses internet access instead of leaking onto your real connection.

- **Image:** `haugene/transmission-openvpn:latest`
- **Web UI:** `http://<your-host>:9091`
- **Upstream docs:** https://haugene.github.io/docker-transmission-openvpn

> **Which VPN stack should I use?** This one is the simplest to get running and supports a long list of OpenVPN providers out of the box. The [Gluetun stack](../gluetun-vpn/) in this repo is the modular alternative — a separate VPN gateway (WireGuard or OpenVPN) that qBittorrent (or any other container) can share. Pick one approach per download client; don't run both for the same job.

## Quick start

```bash
cp .env.example .env
chmod 600 .env
# Edit .env — you MUST set:
#   1. OPENVPN_PROVIDER, OPENVPN_USERNAME, OPENVPN_PASSWORD
#      (some providers need special service credentials, not your web login)
#   2. LOCAL_NETWORK to your real LAN subnet — without it the Web UI
#      becomes unreachable while the tunnel is up
#   3. TRANSMISSION_RPC_USERNAME / TRANSMISSION_RPC_PASSWORD
mkdir -p <MEDIA_PATH>/downloads <MEDIA_PATH>/incomplete <MEDIA_PATH>/watch
docker compose up -d
docker logs transmission_vpn   # watch for a successful tunnel connection
```

Open the Web UI and log in with the RPC credentials from `.env`. Downloads land in `/data/downloads`, which is the same folder the [media management stack](../media-management/) expects — point Radarr/Sonarr at this client in their settings (host IP + port 9091 + your RPC credentials).

## ✅ Verify before you download anything

1. **Exit IP check** — run: `docker exec transmission_vpn curl -s ipinfo.io` and compare the result with your home IP shown in a browser *outside* the VPN. They must differ, and the location should match your chosen VPN server.
2. **Kill-switch test** — the image's scripts route everything through the tunnel and drop traffic if it dies; you can sanity-check by confirming the exit-IP command above *fails* (rather than showing your home IP) when the VPN provider connection is down.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `OPENVPN_PROVIDER` | *(must set)* | Provider name in the image's format (uppercase) |
| `OPENVPN_USERNAME` / `OPENVPN_PASSWORD` | *(placeholders — must set)* | VPN account credentials (secrets) |
| `OPENVPN_CONFIG` | *(empty)* | Optional specific server config name |
| `LOCAL_NETWORK` | `192.168.1.0/24` | **Your** LAN subnet — keeps the Web UI reachable locally |
| `TRANSMISSION_RPC_USERNAME` / `TRANSMISSION_RPC_PASSWORD` | *(placeholders — must set)* | Web UI login (secrets) |
| `TRANSMISSION_PORT` | `9091` | Host port for the Web UI |
| `APPDATA_PATH` | `/opt/appdata` | Config lives in `$APPDATA_PATH/transmission-vpn` |
| `MEDIA_PATH` | `/opt/media` | Media root mounted as `/data` (downloads/incomplete/watch) |
| `PUID` / `PGID` | `1000` | Owner of appdata and media |

**Peer port / port forwarding:** no peer port is published to your router — peers reach Transmission *through the tunnel*. Whether you're connectable for incoming connections depends on your VPN provider's port-forwarding support; the upstream docs cover the per-provider setup.

**Synology / TUN note:** the container needs `/dev/net/tun`. On some NAS systems the TUN device must be enabled on the host first — see the upstream docs for your platform if the container fails to start with a TUN error.

## Security notes

- Your VPN and Web UI credentials are real secrets: `.env` only, `chmod 600`, never committed or screenshotted.
- Keep the Web UI on your LAN (that's what `LOCAL_NETWORK` is for) — never port-forward 9091 to the internet.
- The container needs `NET_ADMIN` and `/dev/net/tun` to run a VPN client. It does not need the Docker socket.
- Only download content you own or otherwise have the right to download.

## Backup

Back up `$APPDATA_PATH/transmission-vpn` (settings + torrent state) and your `.env` (privately).

## Updates

```bash
docker compose pull
docker compose up -d
```

The service carries a Watchtower opt-in label. After any update, re-run the exit-IP check — VPN stacks deserve a 30-second verification after changes.
