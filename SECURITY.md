# Security Policy

## Reporting a problem with these templates

If you find a security issue in one of the templates in this repository — for example a default that exposes a service unsafely — please email **support@wheeltechgroup.us** instead of opening a public issue with exploit details.

## Protecting your own deployment

- Never commit or post your real `.env` files, API keys, passwords, or tokens — including in GitHub Issues. If you are sharing a compose file to ask for help, replace every secret value first.
- Portainer and Watchtower mount the Docker socket (`/var/run/docker.sock`). Anything with access to that socket has effectively root-level control of the host. Treat access to these tools like admin access to the machine itself.
- Do not expose these web interfaces directly to the internet. Use a VPN or an authenticated reverse proxy for remote access.
- Keep the host OS and Docker itself updated, not just the containers.
