# Autoheal

Watches your containers' healthchecks and automatically restarts any container that turns **unhealthy** — the classic fix for services that occasionally hang, lose a connection, or wedge themselves in a way a healthcheck can see.

- **Image:** `willfarrell/autoheal:latest`
- **Web UI:** none — follow along with `docker logs autoheal`
- **Upstream docs:** https://github.com/willfarrell/docker-autoheal

## How it works

Two ingredients are required, and both are opt-in:

1. A container must define a **healthcheck** (many images ship one; you can add your own in Compose).
2. The container must carry the label **`autoheal=true`**:

```yaml
services:
  myapp:
    labels:
      - "autoheal=true"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

When that container's healthcheck reports `unhealthy`, Autoheal restarts it. Nothing else is touched.

## Quick start

```bash
cp .env.example .env
docker compose up -d
```

Then add the `autoheal=true` label (and a healthcheck, if the image lacks one) to the services you want healed, and redeploy them.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `AUTOHEAL_CONTAINER_LABEL` | `autoheal` | `autoheal` = only labeled containers; `all` = every container with a healthcheck |
| `AUTOHEAL_INTERVAL` | `5` | Seconds between health sweeps |
| `AUTOHEAL_START_PERIOD` | `0` | Grace period (seconds) after a container starts before it can be restarted |
| `TZ` | `Etc/UTC` | Timezone for log timestamps |

## Security notes

- Autoheal mounts `/var/run/docker.sock` — **effectively root access to the host**, because restarting containers is its whole job. Run it only on hosts you trust; a compromised Autoheal is a compromised host.
- Prefer the default label mode over `all`: you choose exactly which services may be restarted automatically.

## ⚠️ The restart-loop caveat

Autoheal restarts an unhealthy container; it does not fix *why* it is unhealthy. If the root cause persists (bad config, missing file, full disk), the container will fail its healthcheck again and be restarted again — forever. That's the desired behavior for transient hangs and a noisy loop for real breakage. If you see a container restarting repeatedly in `docker logs autoheal`, go fix the underlying problem and consider removing its label until you have.

## Backup

Autoheal keeps no state — nothing to back up.

## Updates

```bash
docker compose pull
docker compose up -d
```

Autoheal itself carries a Watchtower opt-in label, so the Watchtower stack in this repo will keep it updated.
