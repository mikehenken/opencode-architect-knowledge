# OpenCode MCP Integration

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/mcp-servers

---

## Overview

Model Context Protocol (MCP) is an open protocol that standardizes how AI coding agents communicate with external tools and services. OpenCode supports both local and remote MCP servers.

---

## MCP Server Configuration

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "name-of-mcp-server": {
      "type": "remote",
      "url": "https://mcp.example.com/mcp",
      "enabled": true
    }
  }
}
```

---

## Local Server Configuration

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `type` | String | Yes | Must be `"local"` |
| `command` | Array | Yes | Command and arguments |
| `environment` | Object | No | Environment variables |
| `enabled` | Boolean | No | Enable/disable on startup |
| `timeout` | Number | No | Timeout in ms (default: 5000) |

```json
{
  "mcp": {
    "my-local-mcp-server": {
      "type": "local",
      "command": ["npx", "-y", "my-mcp-command"],
      "enabled": true,
      "environment": {
        "MY_ENV_VAR": "my_env_var_value"
      }
    }
  }
}
```

---

## Remote Server Configuration

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `type` | String | Yes | Must be `"remote"` |
| `url` | String | Yes | URL of the remote MCP server |
| `enabled` | Boolean | No | Enable/disable on startup |
| `headers` | Object | No | Headers to send |
| `oauth` | Object | No | OAuth configuration |
| `timeout` | Number | No | Timeout in ms (default: 5000) |

```json
{
  "mcp": {
    "my-remote-mcp": {
      "type": "remote",
      "url": "https://my-mcp-server.com",
      "enabled": true,
      "headers": {
        "Authorization": "Bearer MY_API_KEY"
      }
    }
  }
}
```

---

## OAuth Configuration

OpenCode automatically handles OAuth for remote MCP servers:

```json
{
  "mcp": {
    "my-oauth-server": {
      "type": "remote",
      "url": "https://mcp.example.com/mcp"
    }
  }
}
```

With pre-registered client:

```json
{
  "mcp": {
    "my-oauth-server": {
      "type": "remote",
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "clientId": "{env:MY_MCP_CLIENT_ID}",
        "clientSecret": "{env:MY_MCP_CLIENT_SECRET}",
        "scope": "tools:read tools:execute"
      }
    }
  }
}
```

Disable OAuth for API key auth:

```json
{
  "mcp": {
    "my-api-key-server": {
      "type": "remote",
      "url": "https://mcp.example.com/mcp",
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:MY_API_KEY}"
      }
    }
  }
}
```

---

## MCP CLI Commands

```bash
# Authenticate with MCP server
opencode mcp auth my-oauth-server

# List all MCP servers
opencode mcp list

# Remove credentials
opencode mcp logout my-oauth-server

# Debug connection
opencode mcp debug my-oauth-server

# View auth status
opencode mcp auth list
```

---

## MCP Tool Permissions

```json
{
  "tools": {
    "mymcp_*": false
  },
  "agent": {
    "my-agent": {
      "tools": {
        "mymcp_*": true
      }
    }
  }
}
```

---

## Popular MCP Servers

| Server | URL | Purpose |
|--------|-----|---------|
| Context7 | `https://mcp.context7.com/mcp` | Documentation search |
| Sentry | `https://mcp.sentry.dev/mcp` | Error tracking |
| Grep by Vercel | `https://mcp.grep.app` | Code snippet search |

---

## Context Management

**Important:** MCP servers add to token context usage. Be selective about which servers are enabled.

From docs:
> Certain MCP servers, like the GitHub MCP server, tend to add a lot of tokens and can easily exceed the context limit.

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

**Architecture:**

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

## Related Files

- [ACP.md](./ACP.md) - Agent Client Protocol
- [Server.md](./Server.md) - Server configuration
- [Permissions.md](./Permissions.md) - Permission system

---

## Citations

- OpenCode MCP Docs: https://opencode.ai/docs/mcp-servers
- Sentry MCP: https://mcp.sentry.dev
- Context7 MCP: https://mcp.context7.com/mcp
- Grep MCP: https://mcp.grep.app
