# Troubleshooting

Common issues when running Lele locally.

## Error Loading Config

```bash
lele status
```

If needed, recreate it:

```bash
lele onboard
```

## Web UI Loads But Cannot Connect

Check the gateway service:
```bash
lele status
```

Typical causes:
- Gateway is not running
- Native channel is not enabled
- Pairing token expired
- CORS origin not allowed

## Pairing PIN Does Not Work

Generate a fresh PIN:
```bash
lele client pin --device "Desktop"
```

Typical causes:
- PIN expired
- Native channel config changed after generating the PIN
- Too many paired clients already exist

## Model Not Available in UI or Session

Check:
- The provider exists in `providers`
- The provider has the expected `models` aliases
- The session/agent uses the expected provider or explicit `provider/model`

## Provider Auth Problems

```bash
lele auth status
lele auth login --provider openai
lele auth login --provider anthropic
```

## No Channels Enabled

Check the `channels` section in config and verify required credentials are present.

## File Upload Fails

Typical causes:
- File exceeds `max_upload_size_mb`
- Invalid multipart request
- Upload directory could not be created

## Native Session Access Denied

Use session keys in your own namespace:
- `native:<client_id>`
- `native:<client_id>:<suffix>`

## Web Server Not Starting

Check:
- Another process uses the port
- Web assets were not built (rebuild with `make build`)

Inspect the web log: `~/.lele/logs/web.log`

## Gateway Starts But Channel Does Not Respond

Typical causes:
- Missing token or URL in channel config
- External webhook/bridge not reachable
- Provider credentials missing

## SQLite Database Issues

The SQLite database is at `~/.lele/lele.db`. If it becomes corrupted:

```bash
# Check database integrity
sqlite3 ~/.lele/lele.db "PRAGMA integrity_check;"
```

To migrate from legacy JSON storage:

```bash
lele migrate-storage --dry-run  # Preview first
lele migrate-storage            # Run migration
```

## Self-Update Issues

```bash
lele update --check   # Check current vs latest
lele version          # Show current version
```

If an update fails or causes problems:

```bash
lele update --rollback   # Restore previous binary
```

The previous binary is kept in `~/.lele/backups/`. Dev builds (`version == "dev"`) require `--force` to update.

## Keyring / Secret Access Issues

If an agent cannot access a secret:
- Check the secret's `scope` — it may be restricted to other agents
- Verify the OS keychain is available (or fallback key file exists)
- Check audit logs for denied access records

## Logs to Inspect

- `~/.lele/logs/info-YYYY-MM-DD.log`
- `~/.lele/logs/errors-YYYY-MM-DD.log`
- `~/.lele/logs/web.log`

## Related Pages

- [[Getting-Started]]
- [[Channels]]
- [[Client-API]]
- [[Self-Update]]
- [[Keyring]]
