# Getting Started

This guide covers installing Lele, initializing its local state, and starting the main services.

## Requirements

- Go toolchain compatible with the project (1.25+)
- `make`
- `bun` for building the embedded web UI

## Install From Script (Recommended)

### Linux / macOS / BSD

```bash
curl -fsSL https://raw.githubusercontent.com/xilistudios/lele/main/install.sh | sh
```

Options:

```bash
# Install a specific version
curl -fsSL https://raw.githubusercontent.com/xilistudios/lele/main/install.sh | sh -s -- --version v0.7.5

# Custom install prefix (default: ~/.local)
curl -fsSL https://raw.githubusercontent.com/xilistudios/lele/main/install.sh | sh -s -- --prefix /usr/local
```

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/xilistudios/lele/main/install.ps1 | iex
```

Options:

```powershell
# Install a specific version
irm https://raw.githubusercontent.com/xilistudios/lele/main/install.ps1 | iex -Args "-Version", "v0.7.5"

# Custom install directory
irm https://raw.githubusercontent.com/xilistudios/lele/main/install.ps1 | iex -Args "-InstallDir", "C:\tools"
```

The scripts detect your OS and architecture, download the correct binary, verify its SHA256 checksum, and install it.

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
├── lele.db          # SQLite database (created at first run)
├── logs/
├── backups/         # Binary backups for rollback
├── tmp/
└── workspace/
```

## Start Services

### Agent CLI

```bash
lele agent
lele agent -m "Summarize this repository"
lele agent --session <id>   # Resume a previous session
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

## Keeping Lele Updated

```bash
lele update --check   # Check if a new version is available
lele update           # Download and install the latest release
lele update --rollback # Revert to the previous version
```

See [[Self-Update]] for full details.

## Common Paths

- Config: `~/.lele/config.json`
- Database: `~/.lele/lele.db`
- Logs: `~/.lele/logs`
- Backups: `~/.lele/backups`
- Workspace: `~/.lele/workspace`

## Useful Make Targets

- `make build` — Build for current OS/arch
- `make build-all` — Cross-compile for all platforms
- `make test` — Run tests
- `make fmt` — Format Go code
- `make vet` — Static analysis
- `make install` — Install to `~/.local/bin`
- `make clean` — Remove build artifacts

## Related Pages

- [[Configuration]]
- [[CLI-Reference]]
- [[Deployment]]
