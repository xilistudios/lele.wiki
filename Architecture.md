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
- **Storage** — `pkg/store` (SQLite backend with JSON fallback)
- **Keyring** — `pkg/keyring` (encrypted secret storage)
- **Context harness** — `pkg/context` (workspace files → system prompt)
- **Heartbeat, cron, health, devices, logging** — Supporting services

## Runtime Flow

Typical gateway flow:

1. Load config
2. Initialize logging
3. Open SQLite database
4. Create message bus
5. Create agent loop
6. Register tools and subagent managers
7. Initialize keyring service
8. Initialize channels
9. Start cron, heartbeat, devices, health server, and channel manager
10. Process inbound and outbound events through the bus

## Storage Layer

All persistent state lives in a single SQLite database (`~/.lele/lele.db`) using a pure-Go driver (`modernc.org/sqlite`) with zero CGO.

Stored entities:
- Sessions and messages
- Cron jobs
- Goals
- Groups
- Auth credentials
- Native clients
- Telegram offset
- Workspace state
- Generic key-value store

Falls back gracefully to legacy JSON files when the store is unavailable. Includes versioned migrations and a CLI migration tool (`lele migrate-storage`).

## Session Unification

All channels route through a unified routing system (`ResolveRoute`) with `peer_kind` and `peer_id` metadata. This means:

- The same user across Telegram, Discord, and Web shares session context
- Identity linking works across channels
- Groups remain isolated per-channel

## Agent Loop

The agent loop is the core runtime that:

- Resolves agents and workspaces
- Manages sessions
- Runs tool loops
- Coordinates subagents
- Evaluates goals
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
- Web

## Keyring Module

The keyring provides encrypted secret storage that agents can reference by name via the `secret` tool. Secrets are AES-256-GCM encrypted on disk with the master key stored in the OS keychain.

See [[Keyring]] for details.

## Native/Web Path

The built-in web UI is served by the gateway. The native channel provides the local REST + WebSocket API used by the web/native client experience.

## Subagents

Subagents are created through dedicated managers that reuse provider/tool loop infrastructure while running isolated delegated tasks. They support configurable model overrides, iteration limits, and goal evaluation.

See [[Subagents]] and [[Goal-System]] for details.

## Related Pages

- [[Configuration]]
- [[Session-and-Workspace]]
- [[Security]]
