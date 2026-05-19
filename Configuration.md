# Configuration

Complete reference for `~/.lele/config.json`.

## Top-Level Sections

- `agents` — Agent defaults and named agents
- `bindings` — Route conversations to named agents
- `session` — Ephemeral session behavior
- `channels` — All channel configs (Telegram, Discord, etc.)
- `providers` — Built-in and custom provider entries
- `tools` — Web search, cron, exec settings
- `heartbeat` — Periodic task execution
- `devices` — Device event monitoring
- `gateway` — Gateway host/port
- `logs` — Logging configuration
- `server` — Unified HTTP server config

## Minimal Example

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.lele/workspace",
      "restrict_to_workspace": true,
      "model": "glm-4.7",
      "max_tokens": 8192,
      "max_tool_iterations": 20
    }
  },
  "providers": {
    "openrouter": {
      "type": "openrouter",
      "api_key": "YOUR_API_KEY"
    }
  }
}
```

## `server`

All HTTP services run on a single port:

```json
{
  "server": {
    "host": "0.0.0.0",
    "port": 8080
  }
}
```

Services served:
- `/` — Web UI
- `/api/v1/*` — Native channel API
- `/api/v1/ws` — WebSocket
- `/health` — Health check
- `/ready` — Readiness check

## `logs`

```json
{
  "logs": {
    "enabled": true,
    "path": "~/.lele/logs",
    "max_days": 7,
    "rotation": "daily"
  }
}
```

## Environment Variables

Many config keys can be overridden via `LELE_*` environment variables:

- `LELE_AGENTS_DEFAULTS_WORKSPACE`
- `LELE_AGENTS_DEFAULTS_MODEL`
- `LELE_CHANNELS_NATIVE_ENABLED`
- `LELE_TOOLS_CRON_EXEC_TIMEOUT_MINUTES`
- `LELE_LOGS_PATH`

## Related Pages

- [[Agents-Models-Providers]]
- [[Channels]]
- [[Tools]]
