# Tailscale — Remote Access (Subnet Router)

Reach your homelab from anywhere with [Tailscale](https://tailscale.com), a mesh VPN built on WireGuard. This container joins your tailnet as a **subnet router**: it advertises your LAN subnet, so your phone or laptop can open your NAS and apps by their normal LAN IPs from anywhere, as if you were home.

- **Image:** `tailscale/tailscale:latest` (official)
- **Web UI:** none — manage it from the [Tailscale admin console](https://login.tailscale.com/admin/machines)
- **Upstream docs:** https://tailscale.com/kb/1282/docker (Docker guide) · https://tailscale.com/kb/1019/subnets (subnet routers)

## How it works

- Tailscale is a **mesh**: your devices connect directly to each other where NAT allows, and through Tailscale's encrypted DERP relays where it doesn't. Tailscale's coordination server handles login and key exchange; it can't read your traffic.
- **Split tunnel by default.** Only tailnet traffic — other tailnet devices plus the LAN subnet this container advertises — goes through Tailscale. Normal internet traffic stays on each device's regular connection, so there's no speed hit for everyday browsing. (Want full tunnel instead? See *Exit node* below.)
- **No port forwarding, no public IP.** The container dials out; nothing on your router changes. It works behind NAT and CGNAT, which is exactly where port forwarding doesn't.
- This is *inbound* remote access — the opposite direction from the [Gluetun](../gluetun-vpn/) and [Transmission VPN](../transmission-vpn/) stacks, which route downloads *out* through a commercial VPN. They complement each other.

## Quick start

1. **Create an auth key** in the admin console: [Settings → Keys → Generate auth key](https://login.tailscale.com/admin/settings/keys). Settings that matter:
   - **Ephemeral: OFF.** Ephemeral nodes are deleted when they go offline — fine for CI runners, wrong for an always-on router.
   - **Reusable:** your choice. One-time is safer; the key is only needed for first login because node state persists in the volume. Reusable is more convenient if you ever wipe the state.
   - **Expiry:** short is fine for the same reason — it only has to survive until first start.
2. **Configure and start:**

   ```bash
   cp .env.example .env
   chmod 600 .env
   # Edit .env: TS_AUTHKEY, and TS_ROUTES set to your actual LAN subnet
   docker compose up -d
   docker logs tailscale   # look for a successful login / node registration
   ```

3. **Approve the subnet route** in the admin console: Machines → your new node → *Edit route settings* → tick your LAN subnet. Until you approve it, the route is advertised but not usable — this is the step everyone forgets.
4. **Disable key expiry for the node** (Machines → node → *Disable key expiry*), or it will drop off your tailnet when the default ~180-day node key expiry hits. This is the standard setting for always-on infrastructure you own.

One client-side note: Windows, macOS, iOS, and Android accept approved subnet routes automatically. **Linux clients don't** — run `sudo tailscale set --accept-routes` on them once.

## ✅ Verify before you rely on it

1. **Off-LAN reachability** — put your phone on cellular (Wi-Fi off), make sure Tailscale is connected on it, and open a LAN-only address, e.g. `http://192.168.1.10:8096` for a service on your LAN. It should load exactly as it does at home.
2. **Split tunnel check** — with Tailscale still connected on the phone, check your public IP in a browser. It should still be your carrier's IP, not your home IP. Only tailnet/LAN traffic is being tunneled.
3. **Admin console** — the node shows as connected, with your subnet route approved.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `TS_AUTHKEY` | *(placeholder — must set for first login)* | Auth key from the admin console (secret) |
| `TS_HOSTNAME` | `homelab-router` | Name this node shows as in your tailnet |
| `TS_ROUTES` | `192.168.1.0/24` | LAN subnet(s) to advertise, comma-separated — match your real subnet |
| `TS_EXTRA_ARGS` | *(empty)* | Extra `tailscale up` flags, e.g. `--advertise-exit-node`, `--accept-dns=false` |
| `APPDATA_PATH` | `/opt/appdata` | Node state lives in `APPDATA_PATH/tailscale` |
| `TZ` | `Etc/UTC` | Timezone for log timestamps |

`PUID`/`PGID` don't apply here — the container runs as root because kernel networking needs `NET_ADMIN`. It does not need the Docker socket.

## Options worth knowing

- **Exit node (full tunnel):** add `--advertise-exit-node` to `TS_EXTRA_ARGS`, approve it in the admin console, and tailnet devices can optionally route *all* their internet traffic through your home connection — handy on untrusted Wi-Fi. It's opt-in per device; the split-tunnel default doesn't change.
- **Userspace networking (no TUN device):** some NAS systems don't expose `/dev/net/tun` to containers, and the container will fail to start. Fix: set `TS_USERSPACE=true` in the compose file and remove the `devices:`, `cap_add:`, and `sysctls:` blocks. It works without special privileges, but kernel mode is the better subnet router — prefer it where the host allows. (On Synology, Tailscale's own DSM package is another route if TUN access fights you.)
- **Sidecar instead of subnet router:** if you'd rather put *one app* on your tailnet with its own name/IP than expose the whole LAN, run Tailscale as a sidecar and give the app `network_mode: service:tailscale` — the same pattern the [Gluetun stack](../gluetun-vpn/) uses — with no `TS_ROUTES`. More locked down, more containers. This template ships the subnet router because it's the one-container way to reach everything.

## Security notes

- **The auth key is a tailnet join credential.** Anyone holding it can add a device to your tailnet until it expires or is revoked. Keep it only in `.env` (`chmod 600`), never commit it, never paste it into an issue or screenshot. After first login you can revoke it in the admin console — the node stays logged in via its state volume.
- **A subnet router exposes your whole LAN to your tailnet.** For a personal tailnet that's the point. If you share your tailnet with anyone, use Tailscale ACLs (and tags) in the admin console to limit who can reach what — don't rely on obscurity.
- Nothing is port-forwarded and no ports are published. If you previously forwarded ports for remote access, this is your chance to close them.
- **Overlapping subnets:** if the network you're visiting uses the same range as your LAN (192.168.1.0/24 is everywhere), the local network wins and your home route is hidden until you leave. Picking a less common home subnet avoids this entirely.

## Backup

Back up `$APPDATA_PATH/tailscale` (node identity — restoring it avoids re-registering as a new device) and your `.env` (privately). Losing the state isn't fatal: generate a fresh auth key, start again, re-approve the route, and delete the stale node in the admin console.

## Updates

```bash
docker compose pull
docker compose up -d
```

The service carries the Watchtower opt-in label. One caution: if this container is your *only* way into your network while traveling, consider removing the label and updating manually while you're home — an auto-update that goes wrong at the wrong moment locks you out until you're back.
