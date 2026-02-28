# OpenCode Integrations

**Version:** 1.2.15  
**Last Updated:** 2026-02-28

---

## IDE Integrations

### Terminal (Primary)

The terminal UI (TUI) is the primary interface for OpenCode.

**Features:**
- Full feature support
- All built-in tools
- All slash commands
- Context awareness

### VS Code / Cursor / Windsurf

**Quick Launch:** `Cmd+Esc` / `Ctrl+Esc`  
**New Session:** `Cmd+Shift+Esc` / `Ctrl+Shift+Esc`  
**File Reference:** `Cmd+Option+K` / `Alt+Ctrl+K`

**Features:**
- Automatic extension installation
- File reference shortcuts
- Context awareness

See [IDE.md](./IDE.md) for details.

### Zed (via ACP)

```json
// ~/.config/zed/settings.json
{
  "agent_servers": {
    "OpenCode": {
      "command": "opencode",
      "args": ["acp"]
    }
  }
}
```

See [ACP.md](./ACP.md) for details.

### JetBrains (via ACP)

```json
// acp.json
{
  "agent_servers": {
    "OpenCode": {
      "command": "/absolute/path/bin/opencode",
      "args": ["acp"]
    }
  }
}
```

See [ACP.md](./ACP.md) for details.

### Neovim

**Avante.nvim:**

```lua
{
  acp_providers = {
    ["opencode"] = {
      command = "opencode",
      args = { "acp" }
    }
  }
}
```

**CodeCompanion.nvim:**

```lua
require("codecompanion").setup({
  interactions = {
    chat = {
      adapter = {
        name = "opencode",
        model = "claude-sonnet-4",
      },
    },
  },
})
```

See [ACP.md](./ACP.md) for details.

---

## MCP Server Integrations

### Popular MCP Servers

| Server | URL | Purpose |
|--------|-----|---------|
| Context7 | `https://mcp.context7.com/mcp` | Documentation search |
| Sentry | `https://mcp.sentry.dev/mcp` | Error tracking |
| Grep by Vercel | `https://mcp.grep.app` | Code snippet search |

### Configuration

```json
{
  "mcp": {
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp"
    },
    "sentry": {
      "type": "remote",
      "url": "https://mcp.sentry.dev/mcp"
    }
  }
}
```

See [MCP.md](./MCP.md) for details.

---

## CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/opencode.yml
jobs:
  review:
    runs-on: ubuntu-latest
    container:
      image: anomaly/opencode:latest
    steps:
      - uses: actions/checkout@v4
      - run: opencode github run
```

### GitHub Agent Installation

```bash
opencode github install
```

---

## External Services

### Helicone (Observability)

```json
{
  "plugin": ["opencode-helicone-session"]
}
```

### WakaTime (Time Tracking)

```json
{
  "plugin": ["opencode-wakatime"]
}
```

### Daytona (Sandboxes)

```json
{
  "plugin": ["opencode-daytona"]
}
```

---

## Community Integrations

### Discord Bot (kimaki)

A Discord bot for OpenCode sessions.

**Source:** https://github.com/remorses/kimaki

### Obsidian Plugin

OpenCode integration for Obsidian note-taking.

**Source:** https://github.com/mtymek/opencode-obsidian

### Mobile Web UI (portal)

Mobile web UI over Tailscale.

**Source:** https://github.com/hosenur/portal

---

## Related Files

- [IDE.md](./IDE.md) - IDE integration details
- [ACP.md](./ACP.md) - ACP protocol
- [MCP.md](./MCP.md) - MCP servers
- [Plugins.md](./Plugins.md) - Plugin system
- [Ecosystem.md](./Ecosystem.md) - Community resources

---

## Citations

- OpenCode Ecosystem: https://opencode.ai/docs/ecosystem
- awesome-opencode: https://github.com/awesome-opencode/awesome-opencode
- opencode.cafe: https://opencode.cafe
