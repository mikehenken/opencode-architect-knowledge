# OpenCode ACP (Agent Client Protocol)

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/acp

---

## ACP Overview

Agent Client Protocol (ACP) is an open protocol that standardizes communication between code editors/IDEs and AI coding agents. Similar to LSP, ACP standardizes agent-editor communication using JSON-RPC over stdio for local agents or HTTP/WebSocket for remote agents.

---

## ACP Support in OpenCode

**Command:** `opencode acp`

### Supported Features

- Built-in tools (file operations, terminal commands)
- Custom tools and slash commands
- MCP servers configured in OpenCode config
- Project-specific rules from `AGENTS.md`
- Custom formatters and linters
- Agents and permissions system

### Unsupported Features

- Some built-in slash commands (e.g., `/undo`, `/redo`)

---

## Zed Integration

**Configuration File:** `~/.config/zed/settings.json`

```json
{
  "agent_servers": {
    "OpenCode": {
      "command": "opencode",
      "args": ["acp"]
    }
  }
}
```

**Keymap:** `~/.config/zed/keymap.json`

```json
[
  {
    "bindings": {
      "cmd-alt-o": [
        "agent::NewExternalAgentThread",
        {
          "agent": {
            "custom": {
              "name": "OpenCode",
              "command": {
                "command": "opencode",
                "args": ["acp"]
              }
            }
          }
        }
      ]
    }
  }
]
```

---

## JetBrains Integration

**Configuration File:** `acp.json`

```json
{
  "agent_servers": {
    "OpenCode": {
      "command": "/absolute/path/bin/opencode",
      "args": ["acp"]
    }
  }
}
```

**Usage:** Select 'OpenCode' agent in AI Chat agent selector.

---

## Neovim Integration

### Avante.nvim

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

### CodeCompanion.nvim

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

---

## MCP vs ACP Comparison

**MCP (Model Context Protocol):**
- Purpose: Connect AI models to external tools and data sources
- Scope: Tool/data provider → AI agent communication
- Participants: MCP servers (providers) and AI agents (consumers)

**ACP (Agent Client Protocol):**
- Purpose: Connect editors/IDEs to AI coding agents
- Scope: Editor/IDE ↔ Agent communication
- Participants: Editors/IDEs (clients) and AI coding agents (servers)

---

## Architecture

```
IDE (ACP Client)
    ↓ JSON-RPC
OpenCode (ACP Server + MCP Client)
    ↓ MCP Protocol
MCP Servers (Local/Remote)
    ↓
External Tools, APIs, Data Sources
```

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

## Related Files

- [MCP.md](./MCP.md) - MCP integration
- [IDE.md](./IDE.md) - IDE integration (VS Code, Cursor, Windsurf)
- [Server.md](./Server.md) - Server configuration

---

## Citations

- OpenCode ACP Docs: https://opencode.ai/docs/acp
- Agent Client Protocol: https://agentclientprotocol.com
- ACP llms.txt: https://agentclientprotocol.com/llms.txt
- Zed Editor: https://zed.dev
- JetBrains AI Assistant ACP: https://www.jetbrains.com/help/ai-assistant/acp.html
- Avante.nvim: https://github.com/yetone/avante.nvim
- CodeCompanion.nvim: https://github.com/olimorris/codecompanion.nvim
