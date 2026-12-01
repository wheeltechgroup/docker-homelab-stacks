# UpSnap

A Wake-on-LAN dashboard: wake, ping, and (where supported) shut down or sleep devices on your local network from a web page.

- **Image:** `ghcr.io/seriousm4x/upsnap:5` (major-version pin; also on Docker Hub as `seriousm4x/upsnap`)
- **Web UI:** `http://<your-host>:8090`
- **Upstream project:** https://github.com/seriousm4x/UpSnap

## Quick start

```bash
cp .env.example .env
# Edit .env: set APPDATA_PATH, TZ, and UPSNAP_SCAN_RANGE to your LAN subnet
docker compose up -d
```

Open the UI and create the first (admin) account, then add your devices by name, IP, and MAC address.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | Host folder for app data; UpSnap data lands in `$APPDATA_PATH/upsnap` |
| `TZ` | `Etc/UTC` | Timezone, used for scheduled wake/sleep cron jobs |
| `UPSNAP_SCAN_RANGE` | `192.168.1.0/24` | Subnet scanned for devices — **set this to your own LAN** |

Data is stored in `$APPDATA_PATH/upsnap` (mounted at `/app/pb_data` in the container). If UpSnap fails to start with permission errors, make sure that folder is writable by the user running the container, or run UpSnap as your own user by adding `user: "<your-uid>:<your-gid>"` to the service (note: running non-root can disable the network scan).

## Why host networking?

Wake-on-LAN magic packets are broadcast traffic, and the device scan needs raw network access (`NET_RAW`). Both require `network_mode: host`, which is why this stack has no `ports:` mapping — UpSnap binds port **8090** directly on the host. To change the port, set `UPSNAP_HTTP_LISTEN` in the compose file (see the commented example).

## Security notes

- UpSnap can power machines on and off. Keep it on your LAN only; use a VPN or authenticated reverse proxy for remote access — do not port-forward it.
- Create the admin account immediately on first launch.
- Target devices need Wake-on-LAN enabled in their BIOS/UEFI and OS settings, and most machines can only be woken over a wired connection.

## Backup

Back up the `$APPDATA_PATH/upsnap` folder — it contains the device list, users, and settings.

## Updates

```bash
docker compose pull
docker compose up -d
```

The image is pinned to the current major version. Moving to a new major version is a deliberate edit of the tag in `docker-compose.yml` — check the upstream release notes first. The service also carries a Watchtower opt-in label for automatic updates within the pinned major version; remove it to opt out.
