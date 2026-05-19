# Subagents

Subagents are independent agent executions that can work in parallel with the main agent.

## Available Tools

### `spawn` (Async)

Runs a task in the background and reports back.

| Parameter | Required | Description |
| --- | --- | --- |
| `task` | Yes | Task for the subagent |
| `label` | No | Short display label |
| `agent_id` | No | Optional target agent |
| `task_id` | No | Continue a paused subagent |
| `guidance` | No | Extra guidance |

### `subagent` (Sync)

Runs a delegated task synchronously and returns the result directly.

| Parameter | Required | Description |
| --- | --- | --- |
| `task` | Yes | Task to execute |
| `label` | No | Display label |

## Practical Use Cases

- **Parallel analysis**: Inspect different parts of a repository simultaneously
- **Background scheduled work**: Cron jobs creating subagents through `spawn`
- **Focused synchronous delegation**: Isolated tool loop with inline results

## Security

Subagents inherit the same safety boundaries as the parent:
- Workspace path restrictions
- Exec deny patterns
- File-size and upload constraints
- Agent-specific allowlists

## Known Constraints

- Subagents do not share the full live message history of the parent session
- Async subagents may pause waiting for more guidance
- Results are reported back as task outcomes

## System Spawn (Internal)

Cron jobs can delegate to subagents via a `spawn` block:

```json
{
  "action": "add",
  "message": "Daily health check",
  "cron_expr": "0 9 * * *",
  "spawn": {
    "task": "Perform health check and report status",
    "label": "healthcheck",
    "agent_id": "coder",
    "guidance": "Report only if problems found"
  }
}
```

This generates a `SYSTEM_SPAWN:` control message that the agent loop processes to start a subagent.

## Related Pages

- [[Skills]]
- [[Tools]]
