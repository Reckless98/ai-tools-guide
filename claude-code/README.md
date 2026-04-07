# Claude Code

Claude Code is Anthropic's terminal-based coding agent. It reads your codebase, makes edits, runs commands, and iterates — all from the command line.

It runs as an interactive session. You describe what you want, it proposes changes, you approve or guide it, and it executes. No IDE required.

## Installation

```bash
npm install -g @anthropic-ai/claude-code
```

Requires Node.js 18+.

## Authentication

Claude Code uses your Anthropic account. On first run it opens a browser for OAuth:

```bash
claude
```

If you have an API key instead:
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
claude
```

### Subscription Note
Claude Code usage through a Claude Pro/Max subscription counts as third-party harness usage. Anthropic bills this under "Extra Usage" separately from your subscription. If you want predictable costs, use an API key with usage limits instead.

## Basic Usage

### Start a Session
```bash
cd /your/project
claude
```

You're now in an interactive session. Type what you want:
```
> Add input validation to the signup form using zod
```

Claude Code will:
1. Read the relevant files
2. Propose changes
3. Ask for approval (or auto-apply depending on permission mode)
4. Make the edits
5. Optionally run tests to verify

### One-Shot Mode
For quick tasks without an interactive session:
```bash
claude -p "Explain what this function does" < src/utils/auth.ts
claude --print "List all TODO comments in this repo"
```

### Permission Modes
```bash
# Ask before every action (default)
claude

# Auto-approve safe actions (reads, writes), ask for dangerous ones
claude --permission-mode auto

# Bypass all permission checks (use in CI or trusted environments)
claude --permission-mode bypassPermissions
```

## Configuration

### Model Selection
Claude Code defaults to the latest Claude model. Override with:
```bash
claude --model claude-sonnet-4.5
```

### Memory
Claude Code supports project-level memory via `CLAUDE.md` files:

```
project-root/
├── CLAUDE.md          ← Project-wide instructions
├── src/
│   └── CLAUDE.md      ← Directory-specific instructions
└── tests/
    └── CLAUDE.md      ← Test-specific instructions
```

Example `CLAUDE.md`:
```markdown
# Project Instructions

- Use TypeScript strict mode
- Tests use Vitest, not Jest
- API routes go in app/api/
- Use server actions for mutations
- Run `npm test` after changes
```

### Ignore Files
Create `.claudeignore` (same syntax as `.gitignore`) to exclude files from context:
```
node_modules/
.next/
dist/
*.lock
```

## Workflows

### Feature Implementation
```
> Implement a password reset flow. The user enters their email,
  gets a reset link, clicks it, and sets a new password.
  Use the existing auth service in src/lib/auth.ts.
```

### Code Review
```
> Review the changes in the last commit. Focus on security issues,
  error handling, and edge cases. Be specific.
```

### Refactoring
```
> Migrate all API routes from pages/api to app/api using
  Next.js App Router conventions. Keep the same request/response
  contracts.
```

### Bug Fixing
```
> The login form submits twice when you click the button fast.
  Find the root cause and fix it.
```

### Test Writing
```
> Write tests for src/lib/billing.ts. Cover the happy path,
  edge cases (zero amount, negative, overflow), and error states.
  Use Vitest.
```

## Using Claude Code with OpenClaw

OpenClaw can spawn Claude Code as a child agent:

```bash
# In OpenClaw config, enable ACPX
openclaw config set plugins.entries.acpx.enabled true --strict-json
```

Then from an OpenClaw session, the agent can run:
```
sessions_spawn(agentId="claude-code", runtime="acp", task="Implement feature X")
```

This lets OpenClaw coordinate Claude Code alongside other agents, add memory, and manage the workflow.

### Non-Interactive Mode for Automation
When spawning Claude Code from scripts or OpenClaw:
```bash
claude --print --permission-mode bypassPermissions "Implement the feature described in issue #42"
```

`--print` disables the interactive TUI.
`--permission-mode bypassPermissions` lets it work without human approval prompts.

## Tips

- **Be specific.** "Add auth" is worse than "Add JWT auth with refresh tokens using jose, store tokens in httpOnly cookies, add middleware to protect /dashboard routes."
- **Point at files.** "Look at src/lib/db.ts and fix the connection pool leak" is better than "fix the database."
- **Let it read first.** If you're not sure where a bug is, say "Find where X happens" before saying "Fix X."
- **Use CLAUDE.md.** Project conventions in a file beat repeating yourself every session.
- **Check the diff.** Claude Code shows what it changed. Read it before approving, especially for security-sensitive code.

## Limitations

- No persistent memory across sessions (use `CLAUDE.md` files as a workaround)
- No background tasks or scheduling
- No web search or browser access
- No multi-model routing
- Single terminal session at a time
- Token usage can be high for large codebases

## Further Reading

- [Anthropic docs](https://docs.anthropic.com/en/docs/claude-code)
- [GitHub](https://github.com/anthropics/claude-code)
