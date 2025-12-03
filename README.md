# Printago Fuse

Fuse is the local bridge that connects your 3D printers to [Printago](https://printago.io). It runs on your local network, discovers printers, and enables remote management through the Printago platform.

It currently supports Bambu Lab printers of all firmware versions as long as they are in LAN mode AND Developer mode (as long as Developer mode is available on that firmware version).

## Quick Start

```bash
docker run -d \
  --name fuse \
  --network host \
  -v fuse-data:/app/data \
  ghcr.io/printago/fuse:latest
```

Then open `http://localhost:8888` in your browser to activate and configure Fuse.

## Image Tags

| Tag | Description |
|-----|-------------|
| `latest` | Stable release, recommended for production |
| `next` | Preview release with latest features, may be less stable |
| `YYYYMMDD-xxxxxxx` | Dated builds with commit SHA for pinning specific versions |

## Ports

| Port | Description |
|------|-------------|
| `8888` | Web interface and API |
| `8889` | Stats WebSocket server (optional, for third-party integrations) |

## Volumes

| Path | Description |
|------|-------------|
| `/app/data` | Database and persistent state (required for data persistence) |

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `FUSE_WEB_PORT` | `8888` | Port for web interface |
| `FUSE_DB_PATH` | `/app/data/fuse-client.db` | Path to SQLite database |
| `STATS_WS_PORT` | `8889` | Port for stats WebSocket server |
| `PRINTAGO_API_URL` | https://api.printago.io | Printago API endpoint |
| `PRINTAGO_WEB_URL` | https://app.printago.io | Printago web app URL  |
| `FUSE_GATEWAY_URL` | wss://fuse.printago.io | WebSocket gateway URL |

## Network Mode

Fuse uses `--network host` to discover printers on your local network via SSDP/mDNS. If you cannot use host networking, you'll need to ensure multicast traffic can reach the container.

## Docker Compose

```yaml
services:
  fuse:
    image: ghcr.io/printago/fuse:latest
    container_name: fuse
    network_mode: host
    volumes:
      - fuse-data:/app/data
    restart: unless-stopped

volumes:
  fuse-data:
```

## Updating

```bash
docker pull ghcr.io/printago/fuse:latest
docker stop fuse
docker rm fuse
# Run the docker run command again
```

Or with Docker Compose:

```bash
docker compose pull
docker compose up -d
```

## Support

- [Printago Documentation](https://docs.printago.io)
- [Open an Issue](https://github.com/printago/fuse/issues)

## License

Proprietary - See [Printago Terms of Service](https://printago.io/terms)
