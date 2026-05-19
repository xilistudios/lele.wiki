# Logging and Observability

Lele writes local logs and exposes simple health endpoints for operational visibility.

## Log Files

Default log path:
```
~/.lele/logs/
```

Typical files:
- `info-YYYY-MM-DD.log`
- `errors-YYYY-MM-DD.log`
- `web.log`

## Log Behavior

- INFO logs go to the info log
- WARN/ERROR/FATAL also go to the error log
- Files rotate by date

## Configuration

```json
{
  "logs": {
    "enabled": true,
    "path": "~/.lele/logs",
    "max_days": 7,
    "rotation": "daily"
  }
}
```

## Debugging Gateway Startup

```bash
lele gateway --debug
```

## Health Endpoints

The gateway exposes `/health` and `/ready` on the configured port.

## What to Check First

### Provider Issues
- Check `errors-YYYY-MM-DD.log`
- Run `lele auth status`
- Run `lele status`

### Channel Issues
- Check `info-YYYY-MM-DD.log`
- Check `errors-YYYY-MM-DD.log`
- Verify channel-specific config values

## Related Pages

- [[Deployment]]
- [[Troubleshooting]]
