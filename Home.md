# Lele

**Lightweight and efficient personal AI assistant** built in Go.

Lele is an independent project focused on delivering a practical AI assistant with a small footprint, fast startup, and a straightforward deployment model. It includes a configurable agent runtime, multi-channel gateway, web UI, native client API, scheduled tasks, subagents, and a workspace-centered automation model.

## Why Lele

- Lightweight Go implementation with a small operational footprint
- Efficient enough to run comfortably on modest Linux machines and boards
- One project for CLI, chat channels, web UI, and local client integrations
- Configurable provider routing with support for direct and OpenAI-compatible backends
- Workspace-first design with skills, memory, scheduled jobs, and sandbox controls

## Key Features

- **Multi-provider routing** with fallback chains and model aliases
- **SQLite storage** for sessions, cron, goals, auth, and state (zero CGO)
- **Encrypted secret storage** via OS keyring with per-agent scoping
- **Skills system** with multi-repo scanning and workspace-level configuration
- **Subagents** for parallel delegated work with goal evaluation
- **Self-update** from GitHub Releases with atomic install and rollback
- **12 messaging channels**: Telegram, Discord, WhatsApp, Slack, LINE, Feishu, QQ, DingTalk, OneBot, MaixCam, Native, Web
- **Built-in web UI** with cron management, skills, background processes, and settings

## Quick Start

```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/xilistudios/lele/main/install.sh | sh

# Windows
irm https://raw.githubusercontent.com/xilistudios/lele/main/install.ps1 | iex

lele onboard
lele agent -m "What can you do?"
```

## Wiki Pages

| Page | Description |
| --- | --- |
| [[Getting-Started]] | Installation, onboarding, and first run |
| [[Architecture]] | High-level system architecture |
| [[CLI-Reference]] | All CLI commands and subcommands |
| [[Configuration]] | Complete config reference |
| [[Agents-Models-Providers]] | Agent defaults, named agents, providers |
| [[Model-Routing]] | How model selection and fallbacks work |
| [[Channels]] | Messaging channel setup (Telegram, Discord, etc.) |
| [[Web-UI]] | Built-in web UI setup and pages |
| [[Client-API]] | REST + WebSocket API reference |
| [[Security]] | Security model, sandbox, and approval flows |
| [[Keyring]] | Encrypted secret storage and the `secret` tool |
| [[Session-and-Workspace]] | Workspace layout and session management |
| [[Skills]] | Skills authoring and management |
| [[Subagents]] | Async and sync subagent system |
| [[Goal-System]] | Persistent goal-driven agent execution |
| [[Tools]] | Tool configuration (web search, exec, cron, secrets) |
| [[Self-Update]] | Self-update system |
| [[Deployment]] | Docker, Kubernetes, production notes |
| [[Logging]] | Logging and observability |
| [[Troubleshooting]] | Common issues and solutions |
| [[Examples]] | Configuration snippets for common setups |

---

**Repository**: [github.com/xilistudios/lele](https://github.com/xilistudios/lele)  
**License**: MIT
