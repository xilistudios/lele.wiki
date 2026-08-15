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
- `llm_loop_timeout_minutes` (default `0` = disabled)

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
        "description": "Specialized coding assistant for development tasks",
        "workspace": "~/.lele/workspace-coder",
        "model": {
          "primary": "my-openai-compatible/fast",
          "fallbacks": ["openrouter/auto"]
        },
        "skills": ["github", "tmux"],
        "subagents": {
          "allow_agents": ["coder", "reviewer"],
          "model": {
            "primary": "my-openai-compatible/o4-mini"
          },
          "max_iterations": 100
        },
        "temperature": 0.2
      }
    ]
  }
}
```

### New Fields

| Field | Type | Description |
| --- | --- | --- |
| `description` | string | Human-readable description, shown in subagent listings and the system prompt |
| `subagents.model` | object | Model override for subagents spawned by this agent |
| `subagents.max_iterations` | int | Iteration limit for subagents (default: 100) |
| `subagents.allow_agents` | []string | Which agent IDs subagents can target (`"*"` for all) |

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

## Adding Providers via TUI

The `/connect` command provides a guided flow with 10 built-in provider presets:

- OpenAI, Anthropic, OpenRouter, Gemini, DeepSeek, Ollama, Zhipu, Groq, Moonshot, NVIDIA

Each preset pre-fills the API base URL, API key hint, and model hint. After saving the provider, the form continues with model configuration (alias, name, context window, max tokens, vision).

## Related Pages

- [[Model-Routing]]
- [[Configuration]]
- [[Keyring]]
