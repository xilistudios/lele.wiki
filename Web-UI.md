# Web UI

Lele includes a built-in local web UI served from embedded assets.

## What It Depends On

The web UI works together with the native channel API.

## Starting the Web UI

```bash
lele gateway
```

The web UI is automatically served by the unified gateway server.

## Configuration

All HTTP services run on a single port:

```json
{
  "server": {
    "host": "0.0.0.0",
    "port": 8080
  }
}
```

The unified server serves:
- `/` — Web UI (SPA)
- `/api/v1/*` — Native channel API
- `/health`, `/ready` — Health checks
- `/api/v1/ws` — WebSocket

## Pairing Flow

1. Generate a pairing PIN
2. Open the web app at `http://host:port`
3. Pair using the PIN
4. Use the native API token/session behind the scenes

Generate a PIN:

```bash
lele client pin --device "Browser"
```

## Operational Notes

- The web server serves embedded assets from the built binary
- If assets are missing, rebuild with `make build`
- The web UI depends on the native channel for chat/config/session APIs
- CORS is automatically handled for localhost origins

## Related Pages

- [[Client-API]]
- [[Getting-Started]]
