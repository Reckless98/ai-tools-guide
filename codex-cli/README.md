# OpenAI Codex CLI

Codex CLI is OpenAI's autonomous coding agent for the terminal. Give it a task, and it reads your codebase, writes code, runs commands, and verifies the result — with minimal hand-holding.

It is more autonomous than Copilot CLI and closer to Claude Code in capability, but uses OpenAI's models (GPT-4.1, GPT-5.4, o3, etc.).

## Installation

```bash
npm install -g @openai/codex
```

Requires Node.js 18+.

## Authentication

Codex CLI uses your OpenAI account. First run triggers OAuth in the browser:

```bash
codex
```

If you have a ChatGPT Plus or Pro subscription, Codex uses that quota. No separate API key needed for the CLI.

For API key auth instead:
```bash
export OPENAI_API_KEY="sk-..."
codex
```

### Subscription Details
- **ChatGPT Plus** — Included, with rate limits (hourly + weekly quotas)
- **ChatGPT Pro** — Higher limits
- **API key** — Pay per token, no rate limit beyond your billing cap

## Basic Usage

### Interactive Mode
```bash
cd /your/project
codex
```

Type your task:
```
> Refactor the database layer to use connection pooling.
  Look at src/db/ for the current implementation.
```

### One-Shot Mode
```bash
codex "Add error handling to all API routes in src/api/"
```

### Quiet Mode (CI/Automation)
```bash
codex --quiet "Run the test suite and fix any failures"
```

## Permission Modes

Codex CLI has three approval levels:

```bash
# Suggest — ask before everything (safest)
codex --approval-mode suggest

# Auto Edit — auto-approve file edits, ask before commands
codex --approval-mode auto-edit

# Full Auto — approve everything (use in trusted environments only)
codex --approval-mode full-auto
```

In `full-auto` mode, Codex reads the codebase, makes changes, runs tests, and iterates until the task is done — without asking you anything. Powerful but risky on production code.

## Configuration

### Model Selection
```bash
# Use a specific model
codex --model gpt-5.4

# Use a smaller/cheaper model for simple tasks
codex --model gpt-4.1-mini
```

### Project Instructions
Create a `AGENTS.md` or `codex.md` file in your project root:

```markdown
# Codex Instructions

- Use TypeScript with strict mode
- Tests use Vitest
- Format with Prettier before committing
- Don't modify files in src/generated/
- Run `npm test` after changes
```

Codex reads this file at the start of every session for project context.

### Environment
```bash
# Set default model
export CODEX_DEFAULT_MODEL="gpt-5.4"

# Set default approval mode
export CODEX_APPROVAL_MODE="auto-edit"
```

## Workflows

### Feature Build
```
> Build a user settings page at /settings with:
  - Profile editing (name, email, avatar)
  - Password change form
  - Notification preferences (email, push, SMS toggles)
  - Delete account with confirmation modal
  Use the existing UI components in src/components/ui/
```

### Bug Fix
```
> Users report that the search returns duplicate results.
  Look at src/lib/search.ts and the Algolia integration.
  Find the root cause and fix it. Run tests after.
```

### Migration
```
> Migrate from Express to Hono. Keep the same route structure
  and middleware chain. Update all imports and tests.
```

### Code Review
```
> Review the last 3 commits for security issues.
  Focus on auth, input validation, and SQL injection.
  Output findings as a markdown table.
```

### Test Generation
```
> Write comprehensive tests for src/lib/billing.ts.
  Cover: subscription creation, proration, cancellation,
  refunds, webhook handling, and edge cases.
```

## Using Codex CLI with OpenClaw

OpenClaw can spawn Codex CLI as a managed child agent:

```bash
# Enable ACPX runtime in OpenClaw
openclaw config set plugins.entries.acpx.enabled true --strict-json
```

From an OpenClaw session:
```
sessions_spawn(agentId="codex", runtime="acp", cwd="/path/to/repo", task="Build feature X")
```

Benefits of running Codex through OpenClaw:
- OpenClaw manages the session lifecycle
- Results feed back into OpenClaw's memory
- Can run multiple Codex instances in parallel
- OpenClaw can review Codex's output before pushing
- Persistent memory across Codex sessions

## Multi-Agent with Codex

### Parallel Builds
Run multiple Codex instances on different repos:
```
OpenClaw → Codex Agent A → /repo-1 (build feature)
        → Codex Agent B → /repo-2 (build feature)
        → waits → reviews both → pushes
```

### Codex + Claude Code
Use Codex to build, Claude Code to review:
```
OpenClaw → Codex → builds the feature
        → Claude Code → reviews the code
        → OpenClaw → merges feedback → pushes final version
```

## Tips

- **Give it file paths.** "Fix the bug in src/auth/login.ts" is faster than "fix the login bug."
- **Set approval mode per task.** Use `suggest` for risky changes, `full-auto` for safe/isolated work.
- **Use AGENTS.md.** Project conventions reduce hallucination and style drift.
- **Check the diff.** Even in auto mode, review what changed before pushing.
- **Scope the task.** "Add rate limiting to POST /api/auth/login" beats "add security."

## Limitations

- No persistent memory across sessions
- No web search or browser
- No background tasks
- No multi-model routing (OpenAI models only, unless through OpenClaw)
- Rate limited by subscription tier
- Can be slow on large codebases (reads many files for context)

## Codex CLI vs Claude Code

| Feature | Codex CLI | Claude Code |
|---|---|---|
| Provider | OpenAI | Anthropic |
| Default model | GPT-5.4 / o3 | Claude Opus 4.6 |
| Autonomy | Higher (full-auto mode) | Medium (approval-based) |
| File editing | Yes | Yes |
| Command execution | Yes | Yes |
| Permission granularity | 3 modes | 3 modes |
| Project memory | AGENTS.md | CLAUDE.md |
| IDE integration | No | No |
| Best for | Autonomous tasks | Deep refactoring |

Both are strong. Pick based on which model you prefer and which subscription you have.

## Further Reading

- [OpenAI Codex docs](https://github.com/openai/codex)
- [OpenAI Platform](https://platform.openai.com)
