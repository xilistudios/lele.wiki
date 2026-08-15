# Keyring

The keyring module provides encrypted secret storage that agents can reference by name without ever exposing raw values in configuration files, logs, or session history.

## How It Works

- Secrets are stored in an AES-256-GCM encrypted vault on disk (`~/.lele/keyring.db`)
- The master encryption key lives in the OS keychain:
  - **macOS**: Keychain
  - **Linux**: GNOME Keychain / KWallet
  - **Windows**: Credential Manager
  - **Headless fallback**: local key file
- Per-agent scoped access control
- In-memory audit ring buffer for all access

## Managing Secrets

### TUI

Use the secrets modal to add, view, and delete secrets interactively.

### CLI

Secrets can be managed through the gateway API.

### Agent Tool

The `secret` tool is available to agents in the system prompt:

| Action | Description |
| --- | --- |
| `list` | Show available secret names, descriptions, and tags (values never shown) |
| `get` | Retrieve a secret value by name for use in API calls or commands |

## Secret Properties

| Field | Description |
| --- | --- |
| `name` | Unique key (e.g. `openai.api_key`) |
| `description` | Human-readable purpose |
| `value` | Plaintext value (only present in decrypted vault) |
| `tags` | Categorization tags (e.g. `["provider", "openai"]`) |
| `scope` | Agent IDs allowed to access (empty = all agents) |
| `created_at` | Creation timestamp |
| `updated_at` | Last update timestamp |
| `created_by` | Source (`tui`, `webui`, `agent:coder`) |

## Scoping

Secrets can be restricted to specific agents:

```json
{
  "name": "github.token",
  "scope": ["coder"]
}
```

An empty scope means the secret is accessible to all agents. When a scoped agent tries to access a secret outside its scope, access is denied and logged.

## Audit Trail

Every keyring access is recorded:

```json
{
  "secret_name": "openai.api_key",
  "agent_id": "coder",
  "session_key": "native:client1:chat",
  "action": "get",
  "timestamp": "2026-08-14T10:30:00Z",
  "granted": true
}
```

## Using Secrets in Commands

The `exec` tool supports `{{SECRET:name}}` placeholders that are substituted with the named secret value at run time. The raw value never appears in logs or session history.

```bash
curl -H "Authorization: Bearer {{SECRET:github.token}}" https://api.github.com/user
```

## Using Secrets in Config

Instead of hardcoding API keys in `config.json`, store them in the keyring and reference them. This keeps sensitive values encrypted at rest and auditable.

## Related Pages

- [[Security]]
- [[Tools]]
- [[Configuration]]
