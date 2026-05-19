# Model Routing

How Lele resolves model selection and fallbacks.

## Sources of Truth

Model selection can come from:
- `agents.defaults.model`
- `agents.defaults.model_fallbacks`
- `agents.list[].model`
- `agents.list[].subagents.model`
- Per-session model overrides
- Provider model aliases under `providers.*.models`

## Common Model Forms

- Explicit provider form: `provider/model` (e.g., `openrouter/auto`)
- Provider alias form: `my-provider/fast`
- Raw model names in contexts where the provider is already known

## Resolution Behavior

The runtime:
1. Respects an explicit provider prefix when present
2. Resolves aliases inside that provider first
3. Normalizes names when possible
4. Falls back to searching across configured providers

## Why Explicit Provider Prefixes Are Better

Recommended:
- `openrouter/auto`
- `openai/gpt-4o-mini`
- `anthropic/claude-sonnet`
- `my-openai-compatible/fast`

## Session-Level Overrides

The native/web flow supports session model updates:

```
PATCH /api/v1/chat/session/<session_key>?action=model
```

## Fallbacks

Configured at default-agent or named-agent level:

```json
{
  "agents": {
    "defaults": {
      "model": "openrouter/auto",
      "model_fallbacks": [
        "openai/gpt-4o-mini",
        "anthropic/claude-sonnet"
      ]
    }
  }
}
```

## Image Models

Image generation/vision defaults:
- `image_model`
- `image_model_fallbacks`
