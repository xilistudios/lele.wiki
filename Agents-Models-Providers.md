# Agents, Models, and Providers

How Lele configures agent defaults, named agents, provider definitions, and model selection.

## Agent Defaults

`agents.defaults` defines the base runtime for the main agent.

Supported fields:
- `workspace`
- `restrict_to_workspace`
- `provider`
- `model`
- `model_fallbacks`
- `image_model`
- `image_model_fallbacks`
- `max_tokens`
- `temperature`
- `max_tool_iterations`

```json
{
  "agents": {
    "defaults": {
      "workspace": "~/.lele/workspace",
      "restrict_to_workspace": true,
      "provider": "openrouter",
      "model": "openrouter/auto",
      "model_fallbacks": [
        "anthropic/claude-sonnet",
        "openai/gpt-4o-mini"
      ],
      "max_tokens": 8192,
      "temperature": 0.7,
      "max_tool_iterations": 20
    }
  }
}
```

## Named Agents

`agents.list` defines additional agent profiles.

```json
{
  "agents": {
    "list": [
      {
        "id": "coder",
        "name": "Coding Agent",
        "workspace": "~/.lele/workspace-coder",
        "model": {
          "primary": "my-openai-compatible/fast",
          "fallbacks": ["openrouter/auto"]
        },
        "skills": ["github", "tmux"],
        "subagents": {
          "allow_agents": ["coder"],
          "model": {
            "primary": "my-openai-compatible/o4-mini"
          }
        },
        "temperature": 0.2
      }
    ]
  }
}
```

## Agent Bindings

Route external conversations to a specific agent:

```json
{
  "bindings": [
    {
      "agent_id": "coder",
      "match": {
        "channel": "telegram",
        "account_id": "123456789"
      }
    }
  ]
}
```

## Providers

Providers support:
- **Built-in**: `anthropic`, `openai`, `openrouter`, `groq`, `zhipu`, `gemini`, `vllm`, `nvidia`, `ollama`, `moonshot`, `deepseek`, `github_copilot`
- **Named OpenAI-compatible**: Custom entries with `type: "openai"`

Common fields: `type`, `api_key`, `api_base`, `proxy`, `auth_method`, `connect_mode`

## Provider Model Aliases

Providers can declare model aliases:

```json
{
  "providers": {
    "my-openai-compatible": {
      "type": "openai",
      "api_key": "YOUR_API_KEY",
      "api_base": "https://example.com/v1",
      "models": {
        "fast": {
          "model": "gpt-4o-mini",
          "vision": true,
          "temperature": 0.7
        },
        "o4-mini": {
          "model": "o4-mini",
          "context_window": 200000,
          "max_tokens": 100000,
          "reasoning": {
            "effort": "medium",
            "summary": "auto"
          }
        }
      }
    }
  }
}
```

## Related Pages

- [[Model-Routing]]
- [[Configuration]]
