# Security Policy

This document describes the security approach taken in this project, including how secrets are managed, how network traffic is isolated, and what should never be committed to version control.

---

## Secret Management

All sensitive values are externalized from `docker-compose.yml` into a local `.env` file that is never committed to this repository.

The `.gitignore` file explicitly blocks `.env` and related secret files from being tracked by Git. The `.env.example` file provides a safe template showing which variables are required, with placeholder values only.

**Variables treated as secrets:**
- WireGuard VPN endpoint IP, port, public key, and private key
- WireGuard assigned tunnel address
- Discord webhook URL

**Never commit:**
- `.env` or any file containing real credentials
- VPN private keys or certificates
- API keys or webhook tokens
- Database connection strings

---

## Network Isolation

Download client traffic is routed exclusively through the Gluetun VPN container using Docker's `network_mode: service:gluetun`. This means:

- qBittorrent, Sonarr, Radarr, Prowlarr, Bazarr, and Cleanuparr have no direct network access — all their traffic flows through the VPN tunnel
- If the VPN connection drops, these containers lose network access entirely — there is no fallback to the host network
- The `restart-qbittorrent` container runs with `network_mode: none`, meaning it has zero network access by design since it only needs access to the Docker socket

Plex runs on host networking specifically to support local network discovery (GDM) and hardware-accelerated transcoding. Plex does not route through the VPN.

---

## Credential Rotation

If any of the following are exposed or suspected compromised, rotate them immediately:

| Credential | How to rotate |
|---|---|
| WireGuard private key | Regenerate keypair in your VPN provider's client portal, update `.env` |
| Discord webhook URL | Delete the webhook in Discord server settings, create a new one, update `.env` |

After rotating, restart the affected containers:
```bash
docker compose restart gluetun   # after VPN credential change
docker compose restart diun      # after Discord webhook change
```

---

## What Is Not Stored in This Repository

- Media files
- Container runtime configuration data (these are generated at runtime and excluded via `.gitignore`)
- Personal or household data of any kind
- Internal network topology beyond what is necessary to document the stack

---

## Reporting

This is a personal homelab project. If you identify a security issue in the configuration, feel free to open an issue.
