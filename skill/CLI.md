# OpenCode CLI Reference

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/cli

---

## Installation Methods

### Quick Install (curl)

```bash
curl -fsSL https://opencode.ai/install | bash
```

### Package Managers

```bash
# npm
npm i -g opencode-ai@latest

# bun
bun i -g opencode-ai@latest

# pnpm
pnpm i -g opencode-ai@latest

# yarn
yarn global add opencode-ai@latest

# Homebrew (macOS/Linux - recommended)
brew install anomalyco/tap/opencode

# Homebrew (official formula, updated less)
brew install opencode

# Windows (Scoop)
scoop install opencode

# Windows (Chocolatey)
choco install opencode

# Arch Linux (Stable)
sudo pacman -S opencode

# Arch Linux (AUR - Latest)
paru -S opencode-bin

# mise (Any OS)
mise use -g opencode

# Nix
nix run nixpkgs#opencode
# Or for latest dev branch:
nix run github:anomalyco/opencode
```

### Installation Directory Priority

1. `$OPENCODE_INSTALL_DIR` - Custom installation directory
2. `$XDG_BIN_DIR` - XDG Base Directory Specification compliant path
3. `$HOME/bin` - Standard user binary directory (if exists)
4. `$HOME/.opencode/bin` - Default fallback

```bash
# Custom installation directory
OPENCODE_INSTALL_DIR=/usr/local/bin curl -fsSL https://opencode.ai/install | bash

# XDG-compliant path
XDG_BIN_DIR=$HOME/.local/bin curl -fsSL https://opencode.ai/install | bash
```

### Desktop App Installation

| Platform | Download |
|----------|----------|
| macOS (Apple Silicon) | `opencode-desktop-darwin-aarch64.dmg` |
| macOS (Intel) | `opencode-desktop-darwin-x64.dmg` |
| Windows | `opencode-desktop-windows-x64.exe` |
| Linux | `.deb`, `.rpm`, or AppImage |

```bash
# macOS (Homebrew)
brew install --cask opencode-desktop

# Windows (Scoop)
scoop bucket add extras
scoop install extras/opencode-desktop
```

---

## Global Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--help` | `-h` | Display help |
| `--version` | `-v` | Print version number |
| `--print-logs` | | Print logs to stderr |
| `--log-level` | | Log level (DEBUG, INFO, WARN, ERROR) |

---

## TUI Command (Default)

```bash
opencode [project]
```

**Flags:**

| Flag | Short | Description |
|------|-------|-------------|
| `--continue` | `-c` | Continue the last session |
| `--session` | `-s` | Session ID to continue |
| `--fork` | | Fork the session when continuing |
| `--prompt` | | Prompt to use |
| `--model` | `-m` | Model to use (provider/model format) |
| `--agent` | | Agent to use |
| `--port` | | Port to listen on |
| `--hostname` | | Hostname to listen on |

---

## Environment Variables

### Standard Variables

| Variable | Type | Description |
|----------|------|-------------|
| `OPENCODE_AUTO_SHARE` | boolean | Automatically share sessions |
| `OPENCODE_GIT_BASH_PATH` | string | Path to Git Bash on Windows |
| `OPENCODE_CONFIG` | string | Path to config file |
| `OPENCODE_TUI_CONFIG` | string | Path to TUI config file |
| `OPENCODE_CONFIG_DIR` | string | Path to config directory |
| `OPENCODE_CONFIG_CONTENT` | string | Inline JSON config content |
| `OPENCODE_DISABLE_AUTOUPDATE` | boolean | Disable automatic update checks |
| `OPENCODE_DISABLE_PRUNE` | boolean | Disable pruning of old data |
| `OPENCODE_DISABLE_TERMINAL_TITLE` | boolean | Disable terminal title updates |
| `OPENCODE_PERMISSION` | string | Inline JSON permissions config |
| `OPENCODE_DISABLE_DEFAULT_PLUGINS` | boolean | Disable default plugins |
| `OPENCODE_DISABLE_LSP_DOWNLOAD` | boolean | Disable automatic LSP downloads |
| `OPENCODE_ENABLE_EXPERIMENTAL_MODELS` | boolean | Enable experimental models |
| `OPENCODE_DISABLE_AUTOCOMPACT` | boolean | Disable automatic context compaction |
| `OPENCODE_DISABLE_CLAUDE_CODE` | boolean | Disable reading from `.claude` |
| `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT` | boolean | Disable reading `~/.claude/CLAUDE.md` |
| `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS` | boolean | Disable loading `.claude/skills` |
| `OPENCODE_DISABLE_MODELS_FETCH` | boolean | Disable fetching models from remote |
| `OPENCODE_FAKE_VCS` | string | Fake VCS provider for testing |
| `OPENCODE_DISABLE_FILETIME_CHECK` | boolean | Disable file time checking |
| `OPENCODE_CLIENT` | string | Client identifier (default: `cli`) |
| `OPENCODE_ENABLE_EXA` | boolean | Enable Exa web search tools |
| `OPENCODE_SERVER_PASSWORD` | string | Enable basic auth for serve/web |
| `OPENCODE_SERVER_USERNAME` | string | Override basic auth username |
| `OPENCODE_MODELS_URL` | string | Custom URL for models config |

### Experimental Variables

| Variable | Type | Description |
|----------|------|-------------|
| `OPENCODE_EXPERIMENTAL` | boolean | Enable all experimental features |
| `OPENCODE_EXPERIMENTAL_ICON_DISCOVERY` | boolean | Enable icon discovery |
| `OPENCODE_EXPERIMENTAL_DISABLE_COPY_ON_SELECT` | boolean | Disable copy on select in TUI |
| `OPENCODE_EXPERIMENTAL_BASH_DEFAULT_TIMEOUT_MS` | number | Default bash timeout in ms |
| `OPENCODE_EXPERIMENTAL_OUTPUT_TOKEN_MAX` | number | Max output tokens for LLM |
| `OPENCODE_EXPERIMENTAL_FILEWATCHER` | boolean | Enable file watcher for entire dir |
| `OPENCODE_EXPERIMENTAL_OXFMT` | boolean | Enable oxfmt formatter |
| `OPENCODE_EXPERIMENTAL_LSP_TOOL` | boolean | Enable experimental LSP tool |
| `OPENCODE_EXPERIMENTAL_DISABLE_FILEWATCHER` | boolean | Disable file watcher |
| `OPENCODE_EXPERIMENTAL_EXA` | boolean | Enable experimental Exa features |
| `OPENCODE_EXPERIMENTAL_LSP_TY` | boolean | Enable experimental LSP type checking |
| `OPENCODE_EXPERIMENTAL_MARKDOWN` | boolean | Enable experimental markdown features |
| `OPENCODE_EXPERIMENTAL_PLAN_MODE` | boolean | Enable plan mode |

---

## Keybinds

Keyboard shortcuts are configurable in `tui.json`. Customizable key bindings for navigation, tool execution, and UI interaction.

**TUI Config Location:** `~/.config/opencode/tui.json`

**Schema:** https://opencode.ai/tui.json

---

## Related Files

- [Commands.md](./Commands.md) - Detailed command reference
- [SDK.md](./SDK.md) - SDK for programmatic access
- [Server.md](./Server.md) - Headless server configuration
- [TUI.md](./TUI.md) - Terminal UI configuration

---

## Citations

- OpenCode CLI Docs: https://opencode.ai/docs/cli
- OpenCode Repository: https://github.com/anomalyco/opencode
- tui.json Schema: https://opencode.ai/tui.json
