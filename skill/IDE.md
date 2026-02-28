# OpenCode IDE Integration

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/ide

---

## Supported IDEs

- VS Code
- Cursor
- Windsurf
- VSCodium

---

## Quick Launch Shortcuts

| Action | macOS | Windows/Linux |
|--------|-------|---------------|
| Quick Launch | `Cmd+Esc` | `Ctrl+Esc` |
| New Session | `Cmd+Shift+Esc` | `Ctrl+Shift+Esc` |
| File Reference | `Cmd+Option+K` | `Alt+Ctrl+K` |

---

## How It Works

OpenCode auto-detects VS Code and forks when running in integrated terminal. The extension installs automatically.

---

## Feature Matrix

| Feature | Terminal | VS Code | ACP:Zed | ACP:JetBrains | ACP:Neovim |
|---------|----------|---------|---------|---------------|------------|
| Built-in Tools | ✅ | ✅ | ✅ | ✅ | ✅ |
| Custom Tools | ✅ | ✅ | ✅ | ✅ | ✅ |
| MCP Servers | ✅ | ✅ | ✅ | ✅ | ✅ |
| AGENTS.md Rules | ✅ | ✅ | ✅ | ✅ | ✅ |
| Formatters/Linters | ✅ | ✅ | ✅ | ✅ | ✅ |
| Agents System | ✅ | ✅ | ✅ | ✅ | ✅ |
| Permissions | ✅ | ✅ | ✅ | ✅ | ✅ |
| Context Awareness | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ |
| File Reference Shortcuts | ✅ | ✅ | ❌ | ❌ | ❌ |
| `/undo` Command | ✅ | ✅ | ❌ | ❌ | ❌ |
| `/redo` Command | ✅ | ✅ | ❌ | ❌ | ❌ |

---

## VS Code Integration

### Automatic Detection

When you run `opencode` in VS Code's integrated terminal:
1. OpenCode detects VS Code environment
2. Automatically installs the OpenCode extension
3. Enables IDE-specific features

### Features Available

- File references with keyboard shortcut
- Context awareness (current file, selection)
- Quick launch shortcuts
- Session management

---

## Cursor Integration

Cursor is a VS Code fork with AI features. OpenCode works similarly to VS Code:

1. Open terminal in Cursor
2. Run `opencode`
3. Automatic extension installation

---

## Windsurf Integration

Windsurf is another VS Code-based IDE. Same integration pattern applies:

1. Open integrated terminal
2. Run `opencode`
3. Automatic extension detection and installation

---

## Terminal Compatibility

### iTerm + fish Layout Issues

- Resize terminal window as temporary workaround
- Check terminal compatibility settings

### tmux Keybinding Conflicts

- OpenCode captures key events
- Configure alternative keybinds in `tui.json`

---

## Configuration Files

### TUI Configuration

**Location:** `~/.config/opencode/tui.json`

**Schema:** https://opencode.ai/tui.json

### Keybind Customization

Keyboard shortcuts are configurable in `tui.json` for:
- Navigation
- Tool execution
- UI interaction

---

## Related Files

- [CLI.md](./CLI.md) - CLI commands
- [ACP.md](./ACP.md) - ACP for other editors (Zed, JetBrains, Neovim)
- [Server.md](./Server.md) - Server configuration

---

## Citations

- OpenCode IDE Docs: https://opencode.ai/docs/ide
- OpenCode TUI Docs: https://opencode.ai/docs/tui
- tui.json Schema: https://opencode.ai/tui.json
