# Examples

Concrete configuration snippets for common setups.

## Minimal Local CLI Setup

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.lele/workspace",
      "restrict_to_workspace": true,
      "provider": "openrouter",
      "model": "openrouter/auto",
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

## Coder Agent With Separate Workspace

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.lele/workspace",
      "provider": "openrouter",
      "model": "openrouter/auto",
      "max_tokens": 8192,
      "max_tool_iterations": 20
    },
    "list": [
      {
        "id": "coder",
        "name": "Coding Agent",
        "description": "Specialized coding assistant",
        "workspace": "~/.lele/workspace-coder",
        "model": {
          "primary": "my-openai-compatible/fast",
          "fallbacks": ["openrouter/auto"]
        },
        "subagents": {
          "model": {
            "primary": "my-openai-compatible/o4-mini"
          },
          "max_iterations": 200
        }
      }
    ]
  }
}
```

## OpenAI-Compatible Provider With Aliases

```json
{
  "providers": {
    "my-openai-compatible": {
      "type": "openai",
      "api_key": "YOUR_API_KEY",
      "api_base": "https://example.com/v1",
      "models": {
        "fast": { "model": "gpt-4o-mini", "vision": true },
        "reasoning": {
          "model": "o4-mini",
          "reasoning": { "effort": "medium" }
        }
      }
    }
  }
}
```

## SearXNG Web Search

```json
{
  "tools": {
    "web": {
      "searxng": {
        "enabled": true,
        "instance_url": "https://search.example.com",
        "categories": "general",
        "language": "auto",
        "safesearch": 0,
        "max_results": 5
      }
    }
  }
}
```

Requires JSON output enabled on the SearXNG instance (`settings.yml` → `search.formats: [html, json]`).

## Cron Jobs

```bash
# Every 2 hours
lele cron add --name reminder --message "Check backups" --every 7200

# Daily at 9 AM
lele cron add --name daily --message "Summarize errors" --cron "0 9 * * *"
```

## Cron Job Spawning a Subagent

```json
{
  "action": "add",
  "message": "Daily health check",
  "cron_expr": "0 9 * * *",
  "spawn": {
    "task": "Perform health check and report status",
    "label": "healthcheck",
    "agent_id": "coder",
    "guidance": "Report only if problems found",
    "model": "anthropic:claude-sonnet"
  }
}
```

## Using the Secret Tool

Agents can reference stored secrets without exposing values:

```
Use the secret tool to get my GitHub token, then use it to authenticate with the API.
```

The agent calls `secret` with `action: "get"` and `name: "github.token"`. The value is substituted at runtime and never appears in logs.

Store secrets via the TUI secrets modal or the keyring API.

## Web UI + Native API

```json
{
  "channels": {
    "web": {
      "enabled": true,
      "host": "0.0.0.0",
      "port": 3005
    },
    "native": {
      "enabled": true,
      "host": "127.0.0.1",
      "port": 18793,
      "max_clients": 5,
      "token_expiry_days": 30
    }
  }
}
```

Run: `lele gateway`

## Telegram Gateway

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allow_from": ["123456789"]
    }
  }
}
```

Run: `lele gateway`

## Self-Update

```bash
lele update --check          # Check for new version
lele update                  # Install latest
lele update --version v0.7.0 # Install specific version
lele update --rollback       # Revert to previous
```

## Related Pages

- [[Agents-Models-Providers]]
- [[Channels]]
- [[Getting-Started]]
- [[Keyring]]
- [[Self-Update]]
