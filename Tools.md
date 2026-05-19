# Tools Configuration

Lele exposes tool-related runtime settings through the `tools` section in config.

## Structure

```json
{
  "tools": {
    "web": {
      "brave": { "enabled": false, "api_key": "", "max_results": 5 },
      "duckduckgo": { "enabled": true, "max_results": 5 },
      "perplexity": { "enabled": false, "api_key": "", "max_results": 5 }
    },
    "cron": {
      "exec_timeout_minutes": 5
    },
    "exec": {
      "enable_deny_patterns": true,
      "custom_deny_patterns": []
    }
  }
}
```

## Web Search

| Backend | Default | Description |
| --- | --- | --- |
| Brave | Disabled | Requires API key |
| DuckDuckGo | Enabled | No API key needed |
| Perplexity | Disabled | Requires API key |

## Exec Tool

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enable_deny_patterns` | bool | `true` | Built-in dangerous-command blocking |
| `custom_deny_patterns` | []string | `[]` | Additional regex patterns to block |

```json
{
  "tools": {
    "exec": {
      "enable_deny_patterns": true,
      "custom_deny_patterns": [
        "\\brm\\s+-r\\b",
        "\\bkillall\\s+python"
      ]
    }
  }
}
```

## Cron Tool

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `exec_timeout_minutes` | int | `5` | Timeout for agent-style cron executions. `0` disables timeout. |

### Cron Execution Modes

1. Direct delivery to a channel
2. Normal agent processing
3. Command execution
4. Subagent delegation via `spawn`

## Environment Variables

- `LELE_TOOLS_WEB_BRAVE_ENABLED=true`
- `LELE_TOOLS_WEB_PERPLEXITY_API_KEY=...`
- `LELE_TOOLS_EXEC_ENABLE_DENY_PATTERNS=false`
- `LELE_TOOLS_CRON_EXEC_TIMEOUT_MINUTES=10`

## Related Pages

- [[Security]]
- [[Subagents]]
- [[Configuration]]
