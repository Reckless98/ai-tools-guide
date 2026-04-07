# OpenClaw

OpenClaw is a self-hosted AI gateway that runs on your machine. It connects to multiple AI providers, gives the agent real tools (shell, files, web, browser), and makes it accessible from anywhere.

It is not a chatbot wrapper. It is an operations layer that coordinates AI models, tools, and workflows from one place.

## What It Actually Does

- **Multi-model routing** — Use Claude, GPT, Gemini, Ollama, or any supported provider through one config. Switch models without changing workflows.
- **Real tool access** — Shell exec, file read/write, web search, browser control, cron scheduling, sub-agent spawning.
- **Persistent memory** — Remembers context across sessions. Knows your machine, your projects, your preferences.
- **Multi-channel** — Talk to it from a TUI, Discord, Telegram, Signal, Slack, or a web UI. Same agent, same tools.
- **Agent orchestration** — Spawn Claude Code, Codex CLI, or other agents as child processes. Coordinate their work.
- **Background work** — Schedule tasks, monitor services, run health checks while you sleep.
- **Skills system** — Install capability packs from ClawHub or write your own.

## Installation

### Prerequisites
- Linux, macOS, or WSL2
- Node.js 20+
- pnpm (recommended) or npm

### Install
```bash
curl -fsSL https://get.openclaw.ai | bash
# or
pnpm install -g openclaw
```

### First Run
```bash
openclaw onboard
```

This walks you through:
1. Choosing a model provider (Copilot, Anthropic, OpenAI, Ollama, etc.)
2. Authenticating
3. Setting up the gateway as a systemd service
4. Creating the workspace

### Verify
```bash
openclaw status
openclaw doctor
openclaw health
```

## Configuration

Config lives at `~/.openclaw/openclaw.json`. Edit it with the CLI or directly.

### Set Default Model
```bash
openclaw models set github-copilot/claude-opus-4.6
```

### Add a Provider
```bash
# OAuth login (Copilot, Codex)
openclaw models auth login --provider github-copilot
openclaw models auth login --provider openai-codex

# API key (Anthropic, OpenAI)
openclaw models auth login --provider anthropic
openclaw models auth login --provider openai
```

### Check Auth Status
```bash
openclaw models status --probe
```

### Key Config Options
```bash
# Set thinking level (off, minimal, low, medium, high, adaptive)
openclaw config set agents.defaults.thinkingDefault "high"

# Set concurrency limits
openclaw config set agents.defaults.maxConcurrent 8 --strict-json
openclaw config set agents.defaults.subagents.maxConcurrent 16 --strict-json

# Increase web fetch limits
openclaw config set tools.web.fetch.maxChars 60000 --strict-json
openclaw config set tools.web.search.maxResults 12 --strict-json

# Set context window (if provider allows more/less than default)
openclaw config set agents.defaults.contextTokens 200000 --strict-json
```

Always restart after config changes:
```bash
openclaw gateway restart
```

## Multi-Agent Setup

OpenClaw can use multiple models simultaneously.

### Add Multiple Providers
```bash
openclaw models auth login --provider github-copilot
openclaw models auth login --provider openai-codex
```

### Model Routing
In your `SOUL.md` workspace file, define routing rules:

```markdown
## Model Routing
- Trivial tasks: execute directly, no debate
- Standard tasks: primary model executes
- Complex/risky tasks: spawn secondary model as adversarial reviewer
- Triage: route to local Ollama model
```

### Debate Pattern
The agent can spawn a subagent on a different model to critique its plan:

1. Primary model (e.g., Claude Opus) creates a plan
2. Secondary model (e.g., GPT-5.4) reviews and critiques
3. Primary model revises based on critique
4. Primary model executes the hardened plan

This is configured through workspace files (`SOUL.md`, `AGENTS.md`), not in `openclaw.json`.

## Workspace Files

OpenClaw reads these files from `~/.openclaw/workspace/`:

| File | Purpose |
|---|---|
| `SOUL.md` | Agent personality, routing rules, behavior |
| `AGENTS.md` | Operating mode, guardrails |
| `USER.md` | Your preferences, timezone, working style |
| `TOOLS.md` | Machine-specific notes, service info |
| `HEARTBEAT.md` | Periodic check instructions |
| `memory/` | Persistent notes, run logs, decisions |

## Skills

Skills are installable capability packs. Browse and install from ClawHub:

```bash
# Search
openclaw skills search "security"
clawhub search "docker"

# Install
openclaw skills install security-hardening
clawhub install agentic-coding

# List installed
clawhub list

# Update all
clawhub update --all
```

Built-in skills include: github, tmux, oracle, healthcheck, coding-agent, skill-creator, mcporter, and more.

## Channels (Discord, Telegram, etc.)

### Discord Setup
1. Create a bot at [discord.com/developers](https://discord.com/developers/applications)
2. Enable Message Content Intent under Bot settings
3. Generate invite URL with bot + applications.commands scopes
4. Add bot to your server

```bash
openclaw config set channels.discord.token "YOUR_BOT_TOKEN"
openclaw config set channels.discord.enabled true --strict-json
openclaw config set plugins.entries.discord.enabled true --strict-json
openclaw gateway restart
```

### Security
- Set `allowFrom` to restrict who can talk to the bot
- Set guild allowlists for server channels
- Keep the gateway on loopback (`bind: "loopback"`)

## MCP Servers

Connect external tools via Model Context Protocol:

```bash
# Add an MCP server
openclaw mcp set context7 '{"command":"npx","args":["-y","@context7/mcp"]}'

# Add filesystem access
openclaw mcp set filesystem '{"command":"npx","args":["-y","@anthropic/mcp-filesystem","/path/to/dir"]}'

# List configured servers
openclaw mcp list
```

## ACP Runtime (Spawning Coding Agents)

OpenClaw can spawn Claude Code, Codex CLI, or other agents as child processes:

```bash
# Enable ACPX
openclaw config set plugins.entries.acpx.enabled true --strict-json
openclaw config set plugins.entries.acpx.config.permissionMode "approve-all"
```

From the agent, it can then spawn coding agents via `sessions_spawn` with `runtime: "acp"`.

## Common Commands

```bash
openclaw status              # Full system status
openclaw gateway restart     # Restart after config changes
openclaw models status       # Check model/auth status
openclaw plugins list        # List all plugins
openclaw logs --follow       # Live gateway logs
openclaw config file         # Show config file path
openclaw config validate     # Validate config
openclaw doctor              # Run diagnostics
openclaw tui                 # Launch terminal UI
```

## Troubleshooting

| Problem | Fix |
|---|---|
| Gateway won't start | `openclaw logs --follow` and check for config errors |
| Model auth expired | `openclaw models auth login --provider <id>` |
| Discord bot not responding | Check `openclaw channels status --probe` |
| MCP server failing | `openclaw mcp list` and check command/args |
| High memory usage | Reduce `maxConcurrent` and `subagents.maxConcurrent` |
| Config not applying | Always run `openclaw gateway restart` after changes |

## Further Reading

- [Official docs](https://docs.openclaw.ai)
- [GitHub](https://github.com/openclaw/openclaw)
- [ClawHub (skills)](https://clawhub.ai)
- [Discord community](https://discord.com/invite/clawd)
