# Getting Started

This guide covers installing Lele, initializing its local state, and starting the main services.

## Requirements

- Go toolchain compatible with the project (1.25+)
- `make`
- `bun` for building the embedded web UI

## Install From Script (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/xilistudios/lele/main/install.sh | sh
```

Options:

```bash
# Install a specific version
curl -fsSL https://raw.githubusercontent.com/xilistudios/lele/main/install.sh | sh -s -- --version v0.1.0

# Custom install prefix (default: ~/.local)
curl -fsSL https://raw.githubusercontent.com/xilistudios/lele/main/install.sh | sh -s -- --prefix /usr/local
```

The script detects your OS and architecture, downloads the correct binary, verifies its SHA256 checksum, and installs it.

## Install From Source

```bash
git clone https://github.com/xilistudios/lele.git
cd lele
make deps
make build
make install
```

Build output: `build/lele`  
Install path: `~/.local/bin/lele`

## First-Time Setup

```bash
lele onboard
```

The onboarding flow can:
- Create `~/.lele/config.json`
- Create the default workspace templates
- Enable the web UI
- Enable the native channel automatically when web is enabled
- Generate a pairing PIN
- Start `gateway` and `web` immediately

## Default Local Layout

```
~/.lele/
├── config.json
├── logs/
├── native_clients.json
├── tmp/
└── workspace/
```

## Start Services

### Agent CLI

```bash
lele agent
lele agent -m "Summarize this repository"
```

### Gateway (Channels + Web + API)

```bash
lele gateway
```

## Web + Native Local Flow

1. Run `lele onboard`
2. Enable the web UI
3. Generate a pairing PIN
4. Start `lele gateway`
5. Open the local web app and pair using the PIN

## Common Paths

- Config: `~/.lele/config.json`
- Logs: `~/.lele/logs`
- Workspace: `~/.lele/workspace`
- Web PID file: `~/.lele/web.pid`
- Web log: `~/.lele/logs/web.log`

## Useful Make Targets

- `make build` — Build for current OS/arch
- `make build-all` — Cross-compile for all platforms
- `make test` — Run tests
- `make fmt` — Format Go code
- `make vet` — Static analysis
- `make install` — Install to `~/.local/bin`
- `make clean` — Remove build artifacts
