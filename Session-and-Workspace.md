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

## Related Pages

- [[Getting-Started]]
- [[Skills]]
