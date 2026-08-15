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

Env override: `LELE_LOGS_PATH`

## Debugging Gateway Startup

```bash
lele gateway --debug
```

## Health Endpoints

The gateway exposes on the configured port:
- `/health` — Basic health status with uptime
- `/ready` — Readiness check (checks all registered health checks)

## What to Check First

### Provider Issues
- Check `errors-YYYY-MM-DD.log`
- Run `lele auth status`
- Run `lele status`

### Channel Issues
- Check `info-YYYY-MM-DD.log`
- Check `errors-YYYY-MM-DD.log`
- Verify channel-specific config values

### Update Issues
- Run `lele update --check` to see current vs latest
- Check `errors-YYYY-MM-DD.log` for download/verification failures
- Run `lele update --rollback` if an update caused problems

## Related Pages

- [[Deployment]]
- [[Troubleshooting]]
- [[Self-Update]]
