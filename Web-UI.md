# Web UI

Lele includes a built-in local web UI served from embedded assets.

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
- `/api/v1/ws` — WebSocket
- `/health`, `/ready` — Health checks

## Pairing Flow

1. Generate a pairing PIN
2. Open the web app at `http://host:port`
3. Pair using the PIN
4. Use the native API token/session behind the scenes

Generate a PIN:

```bash
lele client pin --device "Browser"
```

## Pages

### Chat
The main chat interface with session management, streaming responses, thinking blocks, and tool execution visualization.

### Cron Jobs
Full CRUD for scheduled jobs: list, create, edit, delete, enable/disable, and run-now. Supports message, command, and spawn agent action types with optional model override.

### Skills
Dedicated page for skill management with install/uninstall workflows. Browse available skills and install them with a click.

### Background Processes
Expandable cards with color-coded status badges, terminal-style output viewer, stop button, and SSE real-time streaming.

### Settings
- **Updates**: Check for new versions, install with progress display, one-click rollback
- **SearXNG**: Configure SearXNG instance URL, categories, language, and safesearch
- General configuration management

### Agents
Agent file browsing and editing.

## Features

- **Logout** — Session management with auto-redirect on expiry
- **Pagination** — Load More on chat history (200 per page) instead of eager fetch-all
- **Streaming** — Real-time message streaming via WebSocket with HTTP fallback
- **Subagent monitoring** — Polling for subagent status updates
- **Compaction events** — Rendered as tool cards instead of plain text
- **Session types** — Filter by chat/heartbeat/cron/cron-spawn/subagent

## Operational Notes

- The web server serves embedded assets from the built binary
- If assets are missing, rebuild with `make build`
- The web UI depends on the native channel for chat/config/session APIs
- CORS is automatically handled for localhost origins

## Related Pages

- [[Client-API]]
- [[Getting-Started]]
- [[Self-Update]]
