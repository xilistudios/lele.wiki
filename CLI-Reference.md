# CLI Reference

Complete reference of Lele's top-level CLI commands and subcommands.

## Top-Level Commands

| Command | Description |
| --- | --- |
| `lele onboard` | Initialize config and workspace |
| `lele agent` | Interact with the agent directly |
| `lele auth` | Manage provider authentication |
| `lele gateway` | Start the gateway runtime |
| `lele web` | Manage the web server |
| `lele status` | Show runtime/config status |
| `lele cron` | Manage scheduled jobs |
| `lele migrate` | Migrate from OpenClaw |
| `lele migrate-storage` | Migrate storage from JSON to SQLite |
| `lele skills` | Manage skills |
| `lele client` | Manage native channel clients |
| `lele update` | Self-update from GitHub Releases |
| `lele version` | Show version information |

## `lele agent`

```bash
lele agent
lele agent -m "What changed in this repo?"
lele agent --session <id>    # Resume a previous session
lele agent -s <id>           # Short form
```

When exiting with an active chat, the TUI prints the resume command so you can pick up where you left off.

## `lele auth`

Subcommands: `login`, `logout`, `status`

```bash
lele auth login --provider openai
lele auth login --provider openai --device-code
lele auth login --provider anthropic
lele auth logout --provider openai
lele auth status
```

## `lele gateway`

Starts the main runtime: agent loop, channels, cron service, heartbeat service, device service, config watcher, health endpoints.

```bash
lele gateway --debug
```

## `lele cron`

Subcommands: `list`, `add`, `remove`, `enable`, `disable`

```bash
lele cron list
lele cron add --name reminder --message "Check backups" --every 7200
lele cron add --name daily --message "Summarize errors" --cron "0 9 * * *"
lele cron remove <job_id>
lele cron disable <job_id>
lele cron enable <job_id>
```

## `lele skills`

Subcommands: `list`, `install`, `remove`, `install-builtin`, `list-builtin`, `search`, `show`

```bash
lele skills list
lele skills search
lele skills show weather
lele skills install sipeed/lele-skills/weather
lele skills remove weather
```

Skills are discovered from multiple paths: workspace, global, and custom repos configured in `workspace.skills`.

## `lele client`

Manage native channel clients.

```bash
lele client pin
lele client pin --device "Desktop"
lele client list
lele client pending
lele client remove <client_id>
lele client status
```

## `lele update`

Self-update from GitHub Releases (stable channel only).

```bash
lele update                    # Check and install the latest version
lele update --check            # Only check if an update is available
lele update --yes              # Install without confirmation
lele update --version vX.Y.Z  # Install a specific version
lele update --rollback         # Restore the previous binary from backup
lele update --no-restart       # Do not restart after installing
lele update --force            # Allow updating a dev/local build
```

Options:

| Flag | Description |
| --- | --- |
| `-c, --check` | Check only, do not install |
| `-y, --yes` | Assume yes to prompts |
| `-v, --version` | Install a specific version |
| `-f, --force` | Force update of dev builds |
| `--no-restart` | Skip service restart after install |
| `--rollback` | Revert to the previous version |

Notes:
- Downloads are verified against the release `checksums.txt` before install.
- The previous binary is kept in `~/.lele/backups/` for rollback.
- Dev builds require `--force`.
- Can be disabled with `updates.enabled: false` in config.

See [[Self-Update]] for details.

## `lele migrate-storage`

Migrate persistent state from legacy JSON files to SQLite.

```bash
lele migrate-storage              # Run migration
lele migrate-storage --dry-run    # Preview without changes
lele migrate-storage --rollback   # Revert migration
```

## `lele migrate`

Options: `--dry-run`, `--refresh`, `--config-only`, `--workspace-only`, `--force`, `--openclaw-home`, `--lele-home`

```bash
lele migrate
lele migrate --dry-run
lele migrate --force
```

## Related Pages

- [[Getting-Started]]
- [[Configuration]]
- [[Self-Update]]
