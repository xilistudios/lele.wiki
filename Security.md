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

## Approval Flow

Sensitive actions can surface approval requests through supported channels. The native channel emits `approval.request` and expects an `approve` response from clients.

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
- Prefer explicit provider env vars over hardcoding tokens
- Keep `cors_origins` minimal
- Review custom deny patterns before disabling built-in ones

## Related Pages

- [[Tools]]
- [[Client-API]]
