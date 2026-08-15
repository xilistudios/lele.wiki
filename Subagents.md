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
| `model` | No | Model override (`provider:model` or bare model name) |

### `subagent` (Sync)

Runs a delegated task synchronously and returns the result directly.

| Parameter | Required | Description |
| --- | --- | --- |
| `task` | Yes | Task to execute |
| `label` | No | Display label |

## Model Override

Both `spawn` and `cron` tools accept an optional `model` parameter:

```json
{
  "task": "Review this code",
  "model": "anthropic:claude-sonnet"
}
```

- `provider:model` form requires a configured provider
- Bare model names resolve at runtime

## Iteration Limits

Subagents have a configurable `max_iterations` limit (default: 100), separate from the main agent's limit (default: unlimited).

```json
{
  "agents": {
    "list": [
      {
        "id": "coder",
        "subagents": {
          "max_iterations": 200
        }
      }
    ]
  }
}
```

## Goal Evaluation

Subagents can use goal evaluation to work autonomously toward a defined goal. Two judge modes:

- **SummaryGoalJudge** — evaluates based on conversation summary
- **SubagentGoalJudge** — supervisor that provides specific next steps when saying CONTINUE

Configurable via `LELE_GOAL_JUDGE_MODE` (`inline` or `subagent`).

See [[Goal-System]] for details.

## System Prompt Injection

When an agent has `subagents` config with `allow_agents`, a "Subagents Available" section is injected into the system prompt listing each subagent's ID and description. This lets the LLM know which `agent_id` values are valid for the `spawn` tool.

## Practical Use Cases

- **Parallel analysis**: Inspect different parts of a repository simultaneously
- **Background scheduled work**: Cron jobs creating subagents through `spawn`
- **Focused synchronous delegation**: Isolated tool loop with inline results
- **Goal-driven work**: Autonomous multi-turn task execution

## Security

Subagents inherit the same safety boundaries as the parent:
- Workspace path restrictions
- Exec deny patterns
- File-size and upload constraints
- Agent-specific allowlists
- Per-agent secret scoping via keyring

## Known Constraints

- Subagents do not share the full live message history of the parent session
- Async subagents may pause waiting for more guidance
- Results are reported back as task outcomes
- Max 3 concurrent subagents with background execs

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
    "guidance": "Report only if problems found",
    "model": "anthropic:claude-sonnet"
  }
}
```

This generates a `SYSTEM_SPAWN:` control message that the agent loop processes to start a subagent.

## Related Pages

- [[Goal-System]]
- [[Skills]]
- [[Tools]]
