# Goal System

The goal system lets the agent work autonomously toward a defined objective across multiple turns until achieved or the turn budget is exhausted.

## Overview

Inspired by Hermes Agent, the `/goal` command creates a persistent goal that the agent pursues through iterative execution. The agent evaluates progress after each turn and decides whether to continue, pause, or declare the goal done.

## Usage

### TUI

```
/goal Build a REST API with user authentication and CRUD operations
```

From the welcome screen, `/goal` auto-creates a session.

### Agent Tool

The goal system is managed through the agent loop's internal goal evaluator.

## Goal States

| State | Description |
| --- | --- |
| `active` | Agent is actively working toward the goal |
| `paused` | Goal is paused, can be resumed |
| `done` | Goal has been achieved |
| `blocked` | Goal cannot proceed (missing info, error) |

## Goal Evaluation

Two judge modes for evaluating goal completion:

### SummaryGoalJudge

Evaluates based on the conversation summary. Quick inline evaluation suitable for most goals.

### SubagentGoalJudge

Acts as a supervisor: when it says CONTINUE, it provides a specific next step. This gives more structured guidance for complex goals.

Configurable via environment variable:

```bash
LELE_GOAL_JUDGE_MODE=inline     # Use SummaryGoalJudge (default)
LELE_GOAL_JUDGE_MODE=subagent   # Use SubagentGoalJudge
```

## Turn Budget

Goals have a configurable turn budget to prevent infinite loops:

```
/goal --turns 50 Implement the dashboard feature
```

The agent works autonomously until:
- The goal is achieved (evaluated by the goal judge)
- The turn budget is exhausted
- The goal is manually paused or cleared

## Subcommands

| Command | Description |
| --- | --- |
| `/goal <objective>` | Start pursuing a new goal |
| `/goal status` | Show current goal state and progress |
| `/goal pause` | Pause the current goal |
| `/goal resume` | Resume a paused goal |
| `/goal clear` | Clear the current goal |

## Goal Loop

The goal loop runs on the caller side to prevent deadlocks:

1. Set the goal
2. Run agent turn
3. Evaluate progress (goal judge)
4. If CONTINUE → go to step 2
5. If DONE → mark goal as achieved
6. If budget exhausted → mark as blocked

## Persistence

Goals are persisted in the SQLite database and survive restarts. A resumed session can pick up where a goal left off.

## Practical Use Cases

- **Build a feature**: "Build a REST API with authentication"
- **Refactor code**: "Refactor the session manager to use SQLite"
- **Debug an issue**: "Find and fix the memory leak in the TUI"
- **Write documentation**: "Update all wiki pages to reflect v0.7.5"

## Related Pages

- [[Subagents]]
- [[Session-and-Workspace]]
- [[Skills]]
