# Deployment

Practical local deployment considerations for running Lele continuously.

## Main Process

```bash
lele gateway
```

The gateway runtime starts:
- Agent loop
- Enabled channels
- Cron service
- Heartbeat service
- Device service
- Config watcher
- Unified HTTP server (API, Web UI, health)

## Unified Server

All HTTP services on a single port:

```json
{
  "server": {
    "host": "0.0.0.0",
    "port": 8080
  }
}
```

## Docker Deployment

```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY . .
RUN make build

FROM alpine:latest
COPY --from=builder /app/lele /usr/local/bin/lele
EXPOSE 8080
CMD ["lele", "gateway"]
```

### docker-compose

```yaml
version: '3'
services:
  lele:
    image: lele:latest
    ports:
      - "8080:8080"
    volumes:
      - ~/.lele:/root/.lele
    command: lele gateway
```

## Health Endpoints

- `/health` — Basic health status with uptime
- `/ready` — Readiness check

## Configuration Reloading

The gateway watches the config file and can reload major runtime configuration without a full restart.

## Backups

Important paths to back up:
- `~/.lele/config.json`
- `~/.lele/workspace/`
- `~/.lele/logs/` (optional)

## Production Notes

- Keep logs on persistent storage for auditability
- Keep workspace on reliable local storage
- Prefer explicit provider/model settings
- Review CORS and token expiry for exposed setups
- Single port simplifies firewall and reverse proxy configuration

## Related Pages

- [[Logging]]
- [[Security]]
