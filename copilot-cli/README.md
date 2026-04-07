# GitHub Copilot CLI

GitHub Copilot CLI is GitHub's AI assistant for the terminal. It suggests shell commands, explains code, and helps with Git operations. It also powers the Copilot experience in VS Code, JetBrains, and other editors.

The CLI version is useful when you want quick AI help without leaving the terminal.

## Installation

### Prerequisites
- GitHub account with Copilot subscription (Individual, Business, or Enterprise)
- GitHub CLI (`gh`) installed

### Install
```bash
# Install GitHub CLI first (if not already)
# Ubuntu/Debian
sudo apt install gh

# macOS
brew install gh

# Authenticate
gh auth login

# Install Copilot extension
gh extension install github/gh-copilot
```

### Verify
```bash
gh copilot --version
```

## Usage

### Ask for Shell Commands
```bash
gh copilot suggest "find all files larger than 100MB in this directory"
```

Copilot suggests a command. You can:
- **Run it** directly
- **Revise** with more context
- **Copy** to clipboard
- **Cancel**

### Explain Commands
```bash
gh copilot explain "awk '{print $2}' file.txt | sort | uniq -c | sort -rn"
```

Returns a plain-English explanation of what the command does.

### Interactive Mode
```bash
gh copilot suggest
```

Then type your request interactively. You can choose between:
- **Generic shell command**
- **Git command**
- **GitHub CLI command**

## VS Code Integration

Copilot in VS Code is a separate but related product. Install it from the Extensions marketplace:

1. Open VS Code
2. Extensions → Search "GitHub Copilot"
3. Install both **GitHub Copilot** and **GitHub Copilot Chat**
4. Sign in with your GitHub account

### Key VS Code Features
- **Inline completions** — Tab to accept suggestions as you type
- **Chat panel** — `Ctrl+Shift+I` to open Copilot Chat
- **Inline chat** — `Ctrl+I` to ask questions about selected code
- **Terminal chat** — `Ctrl+Shift+`` in terminal for command suggestions
- **Agent mode** — `@workspace` for repo-wide context

### Copilot Agents in VS Code
```
@workspace Explain the authentication flow in this project
@terminal How do I run the test suite?
@vscode How do I change the color theme?
```

## Configuration

### Model Selection
Copilot supports multiple models. In VS Code settings:
```json
{
  "github.copilot.chat.defaultModel": "claude-sonnet-4.5"
}
```

Available models depend on your subscription tier. Business and Enterprise get access to more models.

### CLI Configuration
The CLI reads from your `gh` auth config. No separate config file needed.

### Proxy/Enterprise
```bash
gh config set http_unix_socket /path/to/socket
# or
export HTTPS_PROXY=http://proxy:8080
```

## Copilot CLI vs Other Tools

| Feature | Copilot CLI | Claude Code | Codex CLI |
|---|---|---|---|
| Command suggestions | Strong | No | No |
| Code editing | No (CLI) / Yes (VS Code) | Yes | Yes |
| File system access | No (CLI) | Yes | Yes |
| Interactive coding session | No | Yes | Yes |
| Shell command explanation | Yes | No | No |
| Multi-file refactoring | No (CLI) / Limited (VS Code) | Yes | Yes |
| Autonomous execution | No | Yes | Yes |
| IDE integration | Best in class | No | No |

### When Copilot CLI Wins
- You need a quick command and don't remember the syntax
- You want to explain a complex pipeline
- You're already in VS Code and want inline help
- You need Git command assistance

### When to Use Something Else
- You need to edit files autonomously → Claude Code or Codex CLI
- You need multi-file refactoring → Claude Code
- You need background tasks or scheduling → OpenClaw
- You need web search or tool orchestration → OpenClaw

## Tips

- **Be specific about your OS.** "Show disk usage on Ubuntu" gets better results than "show disk usage."
- **Use suggest, not explain, for new commands.** `suggest` gives you runnable commands. `explain` breaks down existing ones.
- **Chain with pipes.** You can pipe Copilot output into other commands if you copy the suggestion.
- **Use VS Code Chat for code questions.** The CLI is better for shell/git. VS Code Chat is better for code.

## Limitations

- CLI only suggests commands — it doesn't execute them autonomously
- No file editing capability in CLI mode (VS Code has this)
- No persistent memory
- No web search
- Limited to GitHub's supported models
- Rate limits apply based on subscription tier

## Further Reading

- [GitHub Copilot docs](https://docs.github.com/en/copilot)
- [Copilot CLI docs](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line)
- [VS Code Copilot docs](https://code.visualstudio.com/docs/copilot/overview)
