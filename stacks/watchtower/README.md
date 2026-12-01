# Watchtower

Automatically updates your Docker containers when a newer image is published: it pulls the new image, recreates the container with the same settings, and (optionally) deletes the old image.

- **Image:** `nickfedor/watchtower:latest` — the actively maintained fork. The original `containrrr/watchtower` repository has been archived; this fork is a drop-in replacement with the same flags, environment variables, and labels.
- **Web UI:** none — check its work with `docker logs watchtower`
- **Upstream docs:** https://watchtower.nickfedor.com

## Quick start

```bash
cp .env.example .env
docker compose up -d
```

By default this template runs in **opt-in (label) mode**: Watchtower only updates containers that carry this label:

```yaml
labels:
  - "com.centurylinklabs.watchtower.enable=true"
```

Every other stack in this repository already includes that label on its services. Add it to any of your own compose services you want kept up to date — and leave it off anything you want to update by hand.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `TZ` | `Etc/UTC` | Timezone the schedule is interpreted in |
| `WATCHTOWER_LABEL_ENABLE` | `true` | `true` = opt-in mode (only labeled containers). `false` = update everything except containers labeled `enable=false` |
| `WATCHTOWER_SCHEDULE` | `0 0 4 * * *` | When to check — 6-field cron, daily at 04:00 by default |
| `WATCHTOWER_CLEANUP` | `true` | Remove old images after updating |
| `WATCHTOWER_NOTIFICATION_URL` | *(unset)* | Optional Shoutrrr URL for update notifications (Discord, Telegram, email, etc.) |

## Security notes

- Watchtower mounts `/var/run/docker.sock` — **effectively root access to the host**, because it needs to stop, remove, and recreate containers. Run it only on hosts you trust, and understand that a compromised Watchtower is a compromised host.
- Automatic updates can break things. An upstream image can change configuration formats or drop support for old settings. Opt-in mode, a nighttime schedule, and notifications are the safety rails — keep backups of your appdata so you can roll back.
- For databases and other stateful/critical services, consider leaving the label off and updating deliberately.

## Backup

Watchtower has no data of its own to back up. What matters is backing up the appdata of the containers it updates.

## Updates

Watchtower carries its own opt-in label, so it updates itself on the same schedule. To update manually instead:

```bash
docker compose pull
docker compose up -d
```
