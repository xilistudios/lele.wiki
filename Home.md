# Lele

**Lightweight and efficient personal AI assistant** built in Go.

Lele is an independent project focused on delivering a practical AI assistant with a small footprint, fast startup, and a straightforward deployment model. It includes a configurable agent runtime, multi-channel gateway, web UI, native client API, scheduled tasks, subagents, and a workspace-centered automation model.

## Why Lele

- Lightweight Go implementation with a small operational footprint
- Efficient enough to run comfortably on modest Linux machines and boards
- One project for CLI, chat channels, web UI, and local client integrations
- Configurable provider routing with support for direct and OpenAI-compatible backends
- Workspace-first design with skills, memory, scheduled jobs, and sandbox controls

## Quick Start

```bash
curl -fsSL https://raw.githubusercontent.com/xilistudios/lele/main/install.sh | sh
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
| [[Web-UI]] | Built-in web UI setup |
| [[Client-API]] | REST + WebSocket API reference |
| [[Security]] | Security model, sandbox, and approval flows |
| [[Session-and-Workspace]] | Workspace layout and session management |
| [[Skills]] | Skills authoring and management |
| [[Subagents]] | Async and sync subagent system |
| [[Tools]] | Tool configuration (web search, exec, cron) |
| [[Deployment]] | Docker, Kubernetes, production notes |
| [[Logging]] | Logging and observability |
| [[Troubleshooting]] | Common issues and solutions |
| [[Examples]] | Configuration snippets for common setups |

---

**Repository**: [github.com/xilistudios/lele](https://github.com/xilistudios/lele)  
**License**: MIT
