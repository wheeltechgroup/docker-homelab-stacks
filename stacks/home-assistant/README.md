# Home Assistant

A local home-automation hub: one place to control lights, switches, sensors, thermostats, and media devices from many brands, run automations, and keep that control working when the internet goes down.

- **Image:** `ghcr.io/home-assistant/home-assistant:stable` (official image)
- **Web UI:** `http://<your-host>:8123`
- **Upstream docs:** https://www.home-assistant.io/installation/

## Quick start

```bash
cp .env.example .env
docker compose up -d
```

Open the web UI and complete onboarding — create the administrator account right away. Then add your devices under Settings → Devices & services.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `APPDATA_PATH` | `/opt/appdata` | All configuration, automations, and history live in `$APPDATA_PATH/home-assistant/config` |
| `TZ` | `Etc/UTC` | Timezone for automation schedules and timestamps |

There is no port variable: this stack uses host networking, so the web UI is always on the host's port 8123.

## Why host networking

Home Assistant discovers devices with mDNS, SSDP, and UPnP. Those discovery broadcasts only work reliably with host networking — with bridged networking, auto-discovery breaks for many devices. Keep `network_mode: host` even if you change anything else in this stack.

## What this stack is — and isn't

This is **Home Assistant Container**: just Home Assistant Core in a container. There is no Supervisor and no add-on store, so companion services such as Zigbee2MQTT, ESPHome, or an MQTT broker run as separate containers, not as add-ons. If you want the appliance-style install with the add-on store, use Home Assistant OS on a dedicated machine or VM instead.

The official image runs as root inside the container and does **not** use `PUID` / `PGID` — those variables belong to the LinuxServer.io image only and do nothing here. Don't add them expecting the container to run as a different user.

## USB coordinators (Zigbee / Z-Wave)

If you use a USB coordinator, uncomment the `devices:` section in the compose file and pass it through by its stable `/dev/serial/by-id/` path, not `/dev/ttyUSB0` — the `ttyUSB` number can change across reboots. `privileged: true` is included for USB and Bluetooth access; if you use neither, you can remove it.

## Voice assistants

Home Assistant can be the hub while another assistant does the talking:

- **Alexa / Google via Home Assistant Cloud:** the official route. Voice understanding still goes through Amazon's / Google's cloud — Home Assistant only takes over once the command reaches it — but device control from Home Assistant onward can be local. Start with one device exposed, test it, then expose the rest in batches.
- **Fully local voice:** run Home Assistant's own voice assistant (wake word + speech-to-text + text-to-speech) with a local satellite. That bypasses the cloud assistants entirely, but an Echo used that way stops being an Alexa. The [Voice Assistant](../voice-assistant/) stack in this repo provides the local Whisper + Piper + openWakeWord services for exactly this.

## Security notes

- Create the admin account on first launch — until you do, anyone who can reach port 8123 can claim it.
- This container runs privileged, which is effectively root access to the host. Keep it on your LAN or behind a VPN / authenticated reverse proxy, and never expose port 8123 directly to the internet.
- Home Assistant can control locks, garage doors, and alarms. Only expose those entities to a voice assistant if you understand the risk, and use a PIN where the assistant supports one.

## Backup

Back up `$APPDATA_PATH/home-assistant/config` — configuration, automations, dashboards, and history all live there. Back it up before every update.

## Updates

Home Assistant ships a new release every month and breaking changes are common. This stack deliberately does **not** carry a Watchtower label, like Nextcloud and Immich in this repo. Update by hand, after a backup, and read the release notes first:

```bash
docker compose pull
docker compose up -d
```
