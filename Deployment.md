# Deployment

Practical deployment considerations for running Lele continuously.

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

## Install Options

### Script (Linux/macOS/BSD)

```bash
curl -fsSL https://raw.githubusercontent.com/xilistudios/lele/main/install.sh | sh
```

### PowerShell (Windows)

```powershell
irm https://raw.githubusercontent.com/xilistudios/lele/main/install.ps1 | iex
```

### From Source

```bash
git clone https://github.com/xilistudios/lele.git
cd lele
make build && make install
```

## Docker Deployment

```dockerfile
FROM golang:1.25-alpine AS builder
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

## Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lele
spec:
  replicas: 1
  selector:
    matchLabels:
      app: lele
  template:
    metadata:
      labels:
        app: lele
    spec:
      containers:
      - name: lele
        image: lele:latest
        ports:
        - containerPort: 8080
        volumeMounts:
        - name: lele-data
          mountPath: /root/.lele
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
      volumes:
      - name: lele-data
        persistentVolumeClaim:
          claimName: lele-pvc
```

## Self-Update

Lele can update itself from GitHub Releases (stable channel only), from both the CLI and the Web UI.

CLI:
```bash
lele update --check     # check only
lele update             # install latest (with confirmation)
lele update --rollback  # restore previous binary from backup
```

Web UI: Settings → Updates (check, install with progress, rollback).

Behavior:
- Downloads verified against `checksums.txt` before install
- Atomic install: new binary written to temp file, then swapped
- Previous binary backed up to `~/.lele/backups/` (newest 3 kept)
- Restart uses detected supervisor (systemd user service, or self-exec)
- Docker deployments detected and refused (update the image instead)

Disable with `updates.enabled: false` in config.

See [[Self-Update]] for details.

## Health Endpoints

- `/health` — Basic health status with uptime
- `/ready` — Readiness check

## Configuration Reloading

The gateway watches the config file and can reload major runtime configuration without a full restart.

## Backups

Important paths to back up:
- `~/.lele/config.json`
- `~/.lele/lele.db`
- `~/.lele/workspace/`
- `~/.lele/logs/` (optional)

## Production Notes

- Keep logs on persistent storage for auditability
- Keep workspace on reliable local storage
- Prefer explicit provider/model settings
- Review CORS and token expiry for exposed setups
- Single port simplifies firewall and reverse proxy configuration
- Use `lele update --check` in monitoring to track version drift

## Related Pages

- [[Self-Update]]
- [[Logging]]
- [[Security]]
