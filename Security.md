# Security and Sandbox

Lele defaults to a workspace-first execution model designed to reduce accidental damage from agent tool usage.

## Workspace Restriction

```json
{
  "agents": {
    "defaults": {
      "restrict_to_workspace": true
    }
  }
}
```

When enabled, file and command operations stay bounded to the configured workspace.

## Exec Tool Protection

```json
{
  "tools": {
    "exec": {
      "enable_deny_patterns": true,
      "custom_deny_patterns": []
    }
  }
}
```

Built-in deny patterns block:
- Destructive deletes
- Raw disk writes
- Shutdown and reboot commands
- Shell injection patterns
- Piping downloaded content into shells
- Privilege escalation attempts

## Command Approval Flow

Sensitive actions can surface approval requests through supported channels. The native channel emits `approval.request` and expects an `approve` response from clients.

In the TUI, dangerous shell commands matched by `denyPatterns` trigger an inline approval prompt where the user can approve (y) or reject (n/ESC) with a 5-minute timeout.

## Background Exec Isolation

Background shell processes are scoped to the session that started them. `list_background_execs`, `get_background_exec_output`, and `stop_background_exec` only see processes owned by the acting session (plus those of subagents it spawned).

## Keyring / Secret Storage

Lele includes an encrypted secret storage module (AES-256-GCM) with the master key stored in the OS keychain. Agents reference secrets by name via the `secret` tool without raw values ever appearing in config files, logs, or session history.

Key properties:
- **Zero-friction**: no passphrase prompts; OS session unlock is inherited
- **Zero-leak**: secret values never appear in logs or session history
- **Encrypted at rest**: AES-256-GCM with a 32-byte master key
- **Audited**: every access is recorded with agent ID and timestamp
- **Scoped**: secrets may be restricted to specific agent IDs

See [[Keyring]] for full documentation.

## Native Channel Security

- PIN-based pairing
- Bearer-token auth with refresh tokens
- Session ownership checks
- CORS origin filtering
- Upload limits and TTL cleanup

## Upload Safety

- Size-limited by `max_upload_size_mb`
- Stored under `~/.lele/tmp/uploads/`
- Cleaned up using `upload_ttl_hours`

## Recommendations

- Keep `restrict_to_workspace` enabled
- Use the keyring for API keys instead of hardcoding them in config
- Keep `cors_origins` minimal
- Review custom deny patterns before disabling built-in ones
- Keep `updates.enabled: true` to receive security patches

## Related Pages

- [[Keyring]]
- [[Tools]]
- [[Client-API]]
