# Tools Configuration

Lele exposes tool-related runtime settings through the `tools` section in config.

## Structure

```json
{
  "tools": {
    "web": {
      "brave": { "enabled": false, "api_key": "", "max_results": 5 },
      "duckduckgo": { "enabled": true, "max_results": 5 },
      "perplexity": { "enabled": false, "api_key": "", "max_results": 5 },
      "searxng": { "enabled": false, "instance_url": "", "categories": "general", "language": "auto", "safesearch": 0, "max_results": 5 }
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

When multiple providers are enabled, the priority order is:

1. **Perplexity** — AI-powered search (API key required)
2. **Brave** — independent search index (API key required)
3. **SearXNG** — self-hosted metasearch (no API key)
4. **DuckDuckGo** — HTML scraping fallback (fragile, may break)

### Brave

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | bool | `false` | Enable Brave Search |
| `api_key` | string | empty | Brave API key |
| `max_results` | int | `5` | Result limit |

### DuckDuckGo

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | bool | `true` | Enable DuckDuckGo fallback |
| `max_results` | int | `5` | Result limit |

### Perplexity

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | bool | `false` | Enable Perplexity search |
| `api_key` | string | empty | Perplexity API key |
| `max_results` | int | `5` | Result limit |

### SearXNG

[SearXNG](https://docs.searxng.org/) is a privacy-respecting metasearch engine that aggregates results from 70+ search engines. Self-hosted, no API keys required.

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | bool | `false` | Enable SearXNG |
| `instance_url` | string | empty | SearXNG instance URL |
| `categories` | string | `general` | `general`, `images`, `news`, `science`, `it`, etc. |
| `language` | string | `auto` | Search language code |
| `safesearch` | int | `0` | `0` (off), `1` (moderate), `2` (strict) |
| `max_results` | int | `5` | Result limit |

**Instance requirement**: The SearXNG instance must have JSON output enabled in `settings.yml`:

```yaml
search:
  formats:
    - html
    - json
```

## Secret Tool

The `secret` tool lets agents access encrypted secrets stored in the keyring without exposing raw values in config, logs, or session history.

| Action | Description |
| --- | --- |
| `list` | Show available secret names and metadata (values never shown) |
| `get` | Retrieve a secret value by name |

Secrets are scoped per agent and all access is audited. See [[Keyring]] for full documentation.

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

Background exec processes are scoped to the session that started them. One session cannot read or kill another session's background commands.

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
- `LELE_TOOLS_WEB_SEARXNG_ENABLED=true`
- `LELE_TOOLS_WEB_SEARXNG_INSTANCE_URL=https://search.example.com`
- `LELE_TOOLS_EXEC_ENABLE_DENY_PATTERNS=false`
- `LELE_TOOLS_CRON_EXEC_TIMEOUT_MINUTES=10`

## Related Pages

- [[Security]]
- [[Keyring]]
- [[Subagents]]
- [[Configuration]]
