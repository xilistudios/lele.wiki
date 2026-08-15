# Model Routing

How Lele resolves model selection and fallbacks.

## Sources of Truth

Model selection can come from:
- `agents.defaults.model`
- `agents.defaults.model_fallbacks`
- `agents.list[].model`
- `agents.list[].subagents.model`
- Per-session model overrides (TUI picker, REST API, `/model` command)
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

## Fallback Chain

When the primary model fails (transient errors like 500/502/503, overloaded, timeout), the agent retries with backoff (5s/15s/30s) up to 3 attempts. If all attempts fail, it falls through to the next candidate in the fallback chain.

Cooldown (1m → 5m → 25m → 1h) is only applied when fallback candidates exist. A single-provider agent keeps retrying the same provider.

## Vision Fallback

When the primary model supports vision but a fallback doesn't:
- `read_image` is exposed based on the primary model only
- When the chain fails over to a non-vision model, image content parts are stripped per-candidate
- The vision flag in the system prompt syncs with the session's current model at the start of each agent loop

## Session-Level Overrides

The native/web flow supports session model updates:

```
PATCH /api/v1/chat/session/<session_key>?action=model
```

In the TUI, use the model picker to change the model for the current session.

## Image Models

Image generation/vision defaults:
- `image_model`
- `image_model_fallbacks`

## Why Explicit Provider Prefixes Are Better

Recommended:
- `openrouter/auto`
- `openai/gpt-4o-mini`
- `anthropic/claude-sonnet`
- `my-openai-compatible/fast`

## Related Pages

- [[Agents-Models-Providers]]
- [[Configuration]]
