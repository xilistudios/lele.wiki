# Session and Workspace

Lele is workspace-centered. Prompts, memory, sessions, state, cron jobs, and skills are all anchored to a predictable directory.

## Default Workspace

```
~/.lele/workspace/
```

## Typical Layout

```
~/.lele/workspace/
├── sessions/        # Persisted chat session data
├── memory/          # Long-lived memory files
├── state/           # Runtime state
├── cron/            # Scheduled jobs
├── skills/          # Workspace-local skills
├── AGENT.md         # Primary agent behavior instructions
├── HEARTBEAT.md     # Periodic tasks
├── IDENTITY.md      # Agent identity info
├── MEMORY.md        # Bootstrap memory
├── SOUL.md          # Style, values, personality
└── USER.md          # User preferences
```

## SQLite Storage

All persistent state lives in a single SQLite database (`~/.lele/lele.db`) using a pure-Go driver with zero CGO. This includes:

- Sessions and messages
- Cron jobs
- Goals
- Groups
- Auth credentials
- Native clients
- Telegram offset
- Workspace state
- Generic key-value store

### Incremental Saves

Session persistence uses incremental `INSERT OR REPLACE` for individual messages instead of full JSON encode on every save, reducing I/O and lock contention on long conversations.

### Context-Only Memory

For compacted sessions, evicted messages are no longer held in RAM. SQLite is the single source of truth. Cold load only fetches rows at or above the persisted eviction boundary. This eliminates RAM growth proportional to history length for long-lived sessions.

## Ephemeral Sessions

```json
{
  "session": {
    "ephemeral": true,
    "ephemeral_threshold": 560
  }
}
```

When enabled, idle conversations automatically start fresh after the threshold.

## Resuming Sessions

The TUI supports resuming previous sessions:

```bash
lele agent --session <id>
lele agent -s <id>
```

When exiting with an active chat, the TUI prints the resume command automatically.

## Named-Agent Workspaces

Named agents can use different workspaces:

```json
{
  "agents": {
    "list": [
      {
        "id": "coder",
        "workspace": "~/.lele/workspace-coder"
      }
    ]
  }
}
```

## Temporary Uploads

```
~/.lele/tmp/uploads/
```

Separate from the workspace and cleaned up by TTL.

## Recommendations

- Keep workspace under versioned backups
- Use separate workspaces only for real separation
- Keep `AGENT.md` short — move dynamic facts to `MEMORY.md`
- Use `lele migrate-storage` to move from legacy JSON to SQLite

## Related Pages

- [[Getting-Started]]
- [[Skills]]
- [[Architecture]]
