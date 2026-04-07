# fleetmon — OCPlatform Fleet Monitor

A Rich terminal dashboard that shows all OCPlatform agents, their models, token usage, session state, and proxy/infrastructure health at a glance.

## Requirements

- Python 3.9+
- [rich](https://github.com/Textualize/rich) (`pip3 install rich`)
- OCPlatform CLI in PATH
- `~/.ocplatform/ocplatform.json`
- (Optional) `~/.claude/.credentials.json` for Claude OAuth info
- (Optional) Billing proxy on `http://127.0.0.1:18801`

## Install

### Option 1: Script (recommended)

```bash
git clone https://github.com/jcraft77/OCPlatform-FleetMon.git
cd OCPlatform-FleetMon
pip3 install -r requirements.txt
sudo ln -sf "$(pwd)/fleetmon" /usr/local/bin/fleetmon
```

### Option 2: Standalone Binary

Build a single executable with no Python dependency:

```bash
git clone https://github.com/jcraft77/OCPlatform-FleetMon.git
cd OCPlatform-FleetMon
pip3 install pyinstaller
pip3 install -r requirements.txt
pyinstaller --onefile fleetmon
sudo cp dist/fleetmon /usr/local/bin/fleetmon
```

The binary is architecture-specific — build on the target platform (arm64 Mac, x86 Mac, Linux, etc.).

## Usage

```bash
fleetmon              # Standard dashboard
fleetmon -v           # Include session keys column
fleetmon --no-proxy   # Skip proxy health check
fleetmon --json       # Raw JSON output for scripting
fleetmon --help       # Help
```

## What It Shows

### Global / Infrastructure Panel
- Default model primary & fallbacks
- Claude OAuth token location, subscription type, rate tier, TTL
- Billing proxy health, uptime, requests served, token expiry

### Agent Fleet Table
| Column | Description |
|--------|-------------|
| Agent | Name, color-coded: green=active <5m, yellow=<1h, dim=idle |
| Session Model | Model in use from latest session; shows `base → override` if different |
| Route | **PROXY** (green) or **DIRECT** (yellow/cyan) based on provider |
| Cfg Primary | Configured primary model |
| Fallbacks | Configured fallback chain |
| Tokens | Total tokens in latest session |
| Ctx | Context window size |
| Idle | Time since last activity |
| Session Key | Full session key (verbose mode only) |

### Session Summary
- Total sessions, active counts
- Total tokens across all sessions
- Breakdown by provider

## Data Sources

| Source | What |
|--------|------|
| `~/.ocplatform/assistantplatform.json` | Agent config, model assignments, providers |
| `assistantplatform sessions --all-agents --json` | Live session data, tokens, models |
| `~/.claude/.credentials.json` | Claude OAuth token, subscription type, TTL |
| `http://127.0.0.1:18801/health` | Billing proxy health |

## Notes

- Data is live on each invocation — no daemon or caching
- Session selection picks the most recent non-cron-run, non-subagent session per agent
- When `providerOverride` or `modelOverride` differ from the base, both are shown
- Terminal width auto-detected; defaults to 160 columns in non-interactive mode

## License

MIT
