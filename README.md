# AI Developer Tools Guide

A hands-on reference for setting up and using the major AI coding and automation tools available in 2026. Covers installation, configuration, multi-agent patterns, model routing, and real workflows.

Each tool has its own directory with a detailed guide. This README ties them together and explains how they compare and combine.

## Tools Covered

| Tool | What It Does | Best For |
|---|---|---|
| [OpenClaw](./openclaw/) | Self-hosted AI gateway and automation platform | Orchestration, background tasks, multi-model routing, remote access |
| [Claude Code](./claude-code/) | Anthropic's terminal coding agent | Deep coding sessions, refactoring, complex implementations |
| [GitHub Copilot CLI](./copilot-cli/) | GitHub's terminal AI assistant | Quick edits, shell commands, code suggestions, VS Code integration |
| [OpenAI Codex CLI](./codex-cli/) | OpenAI's autonomous coding agent | Autonomous file editing, repo-wide changes, task execution |

## How They Relate

These tools are not competitors — they operate at different layers:

```
┌─────────────────────────────────────────┐
│           OpenClaw (Gateway)            │
│  Orchestration · Memory · Scheduling    │
│  Multi-model · Remote access · Ops      │
├──────────┬──────────┬───────────────────┤
│ Claude   │ Copilot  │ Codex CLI         │
│ Code     │ CLI      │                   │
│          │          │                   │
│ Deep     │ Quick    │ Autonomous        │
│ coding   │ edits    │ tasks             │
└──────────┴──────────┴───────────────────┘
```

**OpenClaw** sits above the others. It can spawn Claude Code, Copilot, or Codex as child agents and coordinate their work. It adds persistent memory, scheduling, web search, browser control, and multi-channel access (Discord, Telegram, etc.).

**Claude Code, Copilot CLI, and Codex CLI** are direct terminal tools. You open a terminal, run them, do your work, and close them. No persistence between sessions, no orchestration, no background tasks.

## When to Use What

| Scenario | Best Tool |
|---|---|
| Quick shell command or one-liner | Copilot CLI |
| Implement a feature in a repo | Claude Code or Codex CLI |
| Refactor across many files | Claude Code |
| Autonomous "just do it" task | Codex CLI |
| Research + implement workflow | OpenClaw |
| Monitor services, schedule checks | OpenClaw |
| Coordinate multiple coding agents | OpenClaw |
| Chat from your phone while AFK | OpenClaw (via Discord/Telegram) |
| Code review with AI | Claude Code or Copilot CLI |
| Multi-model debate (Opus vs GPT) | OpenClaw |

## Multi-Agent Patterns

The real power comes from combining these tools. Here are proven patterns:

### Pattern 1: OpenClaw as Coordinator
```
You → OpenClaw → spawns Codex CLI → builds feature
                → spawns Claude Code → reviews the code
                → compares outputs → pushes the better one
```

### Pattern 2: Debate Before Execute
```
You → OpenClaw (Opus) → plans approach
    → spawns GPT-5.4 → critiques the plan
    → Opus revises → executes hardened plan
```

### Pattern 3: Parallel Builds
```
You → OpenClaw → spawns Agent A → builds App 1
              → spawns Agent B → builds App 2
              → waits for both → pushes both to GitHub
```

### Pattern 4: Direct CLI for Speed
```
You → Claude Code → implement feature → done
(No orchestration overhead when you don't need it)
```

## Model Routing Strategy

Not every task needs a frontier model. Route by complexity:

| Task Type | Model | Why |
|---|---|---|
| Triage, classification, quick summaries | Local (Ollama qwen2.5:7b) | Free, fast, no API call |
| Standard coding, config, research | Claude Opus 4.6 or GPT-5.4 | Strong reasoning, good tool use |
| Adversarial review, second opinion | GPT-5.4 (if primary is Opus) | Different architecture catches different bugs |
| Cost-sensitive batch work | Claude Sonnet or GPT-4.1 | Cheaper per token, still capable |

## Directory Structure

```
ai-tools-guide/
├── README.md              ← You are here
├── openclaw/
│   └── README.md          ← Full OpenClaw setup and usage guide
├── claude-code/
│   └── README.md          ← Claude Code setup and workflow guide
├── copilot-cli/
│   └── README.md          ← Copilot CLI setup and usage guide
├── codex-cli/
│   └── README.md          ← Codex CLI setup and usage guide
└── LICENSE
```

## Quick Start

Pick the tool you want to set up and read its guide:

1. **New to AI tools?** Start with [Copilot CLI](./copilot-cli/) — lowest barrier to entry.
2. **Want a coding agent?** Read [Claude Code](./claude-code/) or [Codex CLI](./codex-cli/).
3. **Want the full platform?** Read [OpenClaw](./openclaw/) — it contains the others.

## License

MIT
