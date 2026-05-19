# Architecture

High-level map of Lele's runtime architecture.

## Main Components

- **CLI entrypoints** — `cmd/lele`
- **Agent loop** — `pkg/agent`
- **Provider and model config** — `pkg/config`
- **Tools** — `pkg/tools`
- **Channels** — `pkg/channels`
- **Message bus** — `pkg/bus`
- **Sessions and state** — `pkg/session`, `pkg/state`
- **Heartbeat, cron, health, devices, logging** — Supporting services

## Runtime Flow

Typical gateway flow:

1. Load config
2. Initialize logging
3. Create message bus
4. Create agent loop
5. Register tools and subagent managers
6. Initialize channels
7. Start cron, heartbeat, devices, health server, and channel manager
8. Process inbound and outbound events through the bus

## Agent Loop

The agent loop is the core runtime that:

- Resolves agents and workspaces
- Manages sessions
- Runs tool loops
- Coordinates subagents
- Emits outbound events for channels

## Channels

Channels convert external input/output into the shared internal bus format. Current support includes:

- Telegram
- WhatsApp
- Feishu
- Discord
- MaixCam
- QQ
- DingTalk
- Slack
- LINE
- OneBot
- Native (REST + WebSocket)

## Native/Web Path

The built-in web UI is served by the gateway. The native channel provides the local REST + WebSocket API used by the web/native client experience.

## Subagents

Subagents are created through dedicated managers that reuse provider/tool loop infrastructure while running isolated delegated tasks.
