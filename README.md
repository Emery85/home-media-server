# Home Media Server

A self-hosted home media server stack built on Docker Compose, running on a dedicated Linux host. The stack combines a media server, automated library management, subtitle handling, and a VPN-routed download client into a single deployable configuration.

---

## Stack Overview

| Container | Purpose |
|---|---|
| [Gluetun](https://github.com/qdm12/gluetun) | VPN gateway — all download traffic routed through WireGuard |
| [Plex](https://www.plex.tv) | Media server with hardware-accelerated transcoding |
| [qBittorrent](https://www.qbittorrent.org) | Download client, network isolated behind VPN |
| [Sonarr](https://sonarr.tv) | TV series library automation |
| [Radarr](https://radarr.video) | Movie library automation |
| [Prowlarr](https://github.com/Prowlarr/Prowlarr) | Indexer management for Sonarr and Radarr |
| [Bazarr](https://www.bazarr.media) | Automated subtitle management |
| [Cleanuparr](https://github.com/Cleanuparr/Cleanuparr) | Download queue health monitoring |
| [restart-qbittorrent](https://github.com/jakub95/restart-qbittorrent) | Automatic download client recovery after VPN restarts |
| [Diun](https://crazymax.dev/diun/) | Container image update monitoring with Discord notifications |

### Architecture

All download client traffic (qBittorrent, Sonarr, Radarr, Prowlarr, Bazarr, Cleanuparr) is routed exclusively through the Gluetun VPN container using Docker's `network_mode: service:gluetun`. If the VPN connection drops, download traffic stops — it does not fall back to the host network.

Plex runs on host networking to enable local network discovery and hardware-accelerated transcoding via GPU passthrough.

---

## Prerequisites

- Linux host with Docker and Docker Compose installed
- WireGuard VPN credentials from your VPN provider
- GPU with `/dev/dri` available for Plex hardware transcoding (optional)
- Discord server with a webhook configured for update notifications (optional)

---

## Setup

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/home-media-server.git
cd home-media-server
```

**2. Create your environment file**
```bash
cp .env.example .env
```

**3. Edit `.env` with your values**
```bash
nano .env
```

Fill in all required values — VPN credentials, media path, timezone, and Discord webhook. See `.env.example` for full reference and descriptions of each variable.

**4. Create required directories**

Ensure your media path and Docker config directories exist on the host before starting:
```bash
mkdir -p ~/docker-media-server/{gluetun,qbittorrent,plex,Sonarr,Radarr,Prowlarr,Bazarr,Cleanuparr,diun}
```

**5. Start the stack**
```bash
docker compose up -d
```

**6. Verify VPN is active before using download client**

Check that Gluetun has established a connection before using qBittorrent:
```bash
docker logs gluetun | grep "VPN"
```

---

## Service Ports

| Service | Port | Notes |
|---|---|---|
| qBittorrent Web UI | 8080 | Access via `http://host-ip:8080` |
| Sonarr | 8989 | Access via `http://host-ip:8989` |
| Radarr | 7878 | Access via `http://host-ip:7878` |
| Prowlarr | 9696 | Access via `http://host-ip:9696` |
| Bazarr | 6767 | Access via `http://host-ip:6767` |
| Cleanuparr | 11011 | Access via `http://host-ip:11011` |
| Plex | 32400 | Access via `http://host-ip:32400/web` |

---

## Media Library Structure

The stack expects media organized into named subdirectories under a single base path. Set `MEDIA_PATH` in your `.env` to point to that base directory. Expected subdirectories:

```
$MEDIA_PATH/
  Anime/
  TV Shows/
  TV Kids/
  Movies/
  Movies Kids/
  Christmas/
  Easter/
  Family Videos/
  Workouts/
  Temp/          ← download staging area
```

---

## Update Monitoring

Diun checks for container image updates every Saturday at 10:00 AM and sends a notification to a configured Discord webhook. To configure, set `DISCORD_WEBHOOK_URL` in your `.env` file.

---

## Security

See [SECURITY.md](SECURITY.md) for the full security approach including secret management, network isolation, and credential handling.

---

## License

Personal use. All rights reserved.
