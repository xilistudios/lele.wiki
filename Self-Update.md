# Self-Update

Lele can check for new releases, download the right binary, verify its checksum, install it atomically, and restart — all without external tools.

## CLI Usage

```bash
lele update                    # Check and install the latest version
lele update --check            # Only check if an update is available
lele update --yes              # Install without confirmation
lele update --version v0.7.0   # Install a specific version
lele update --rollback         # Restore the previous binary from backup
lele update --no-restart       # Do not restart after installing
lele update --force            # Allow updating a dev/local build
```

## Web UI

Settings → Updates provides:
- Version check with current vs latest display
- One-click install with progress display
- Rollback to previous version

## REST API

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/system/version` | Get current and latest version info |
| POST | `/api/v1/updates/check` | Check for updates |
| POST | `/api/v1/updates/apply` | Apply an update |
| GET | `/api/v1/updates/status` | Get update status |
| POST | `/api/v1/updates/rollback` | Rollback to previous version |
| POST | `/api/v1/system/restart` | Restart the service |

## How It Works

1. **Check**: Queries GitHub Releases for the latest version
2. **Download**: Downloads the binary for the current OS/architecture
3. **Verify**: Validates SHA256 checksum against the release `checksums.txt`
4. **Install**: Atomic swap — new binary written to temp file, then renamed in place
5. **Backup**: Previous binary saved to `~/.lele/backups/` (newest 3 kept)
6. **Restart**: Uses detected supervisor (systemd user service, or self-exec fallback)

## Configuration

```json
{
  "updates": {
    "enabled": true,
    "channel": "stable",
    "repo": ""
  }
}
```

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | bool | `true` | Allow checking and applying updates |
| `channel` | string | `"stable"` | Release channel (only `stable` supported) |
| `repo` | string | `""` | Override GitHub repo (`owner/name`) |

Env overrides: `LELE_UPDATES_ENABLED`, `LELE_UPDATES_CHANNEL`, `LELE_UPDATES_REPO`.

## Safety

- Downloads are verified against `checksums.txt` before install
- Install is atomic (no partial writes)
- Previous binary is always backed up
- Docker deployments are detected and refused (update the image instead)
- Dev builds (`version == "dev"`) require `--force`

## Rollback

If an update causes problems:

```bash
lele update --rollback
```

This restores the binary from `~/.lele/backups/` and restarts.

## Disabling

Set `updates.enabled: false` in config or `LELE_UPDATES_ENABLED=false` as an environment variable.

## Related Pages

- [[CLI-Reference]]
- [[Deployment]]
- [[Configuration]]
