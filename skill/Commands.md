# OpenCode Commands Reference

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/cli

---

## agent Command

```bash
opencode agent [command]
```

**Subcommands:**

| Command | Description |
|---------|-------------|
| `create` | Create a new agent with custom configuration |
| `list` | List all available agents |

**Example:**

```bash
opencode agent create
# Interactive wizard for creating custom agents

opencode agent list
# Lists all configured agents
```

---

## attach Command

```bash
opencode attach [url]
```

Attach a terminal to a running OpenCode backend server.

**Flags:**

| Flag | Short | Description |
|------|-------|-------------|
| `--dir` | | Working directory to start TUI in |
| `--session` | `-s` | Session ID to continue |

**Example:**

```bash
# Start backend server for web/mobile access
opencode web --port 4096 --hostname 0.0.0.0

# In another terminal, attach TUI to the running backend
opencode attach http://10.20.30.40:4096
```

---

## auth Command

```bash
opencode auth [command]
```

**Subcommands:**

| Command | Description |
|---------|-------------|
| `login` | Configure API keys for providers |
| `list` / `ls` | List all authenticated providers |
| `logout` | Remove credentials for a provider |

**Credentials Storage:** `~/.local/share/opencode/auth.json`

```bash
opencode auth login
# Interactive login for any provider from Models.dev

opencode auth list
# Shows all configured providers

opencode auth logout
# Removes provider credentials
```

---

## github Command

```bash
opencode github [command]
```

**Subcommands:**

| Command | Description |
|---------|-------------|
| `install` | Install GitHub agent in repository |
| `run` | Run the GitHub agent (typically in Actions) |

**Flags for `run`:**

| Flag | Description |
|------|-------------|
| `--event` | GitHub mock event to run the agent for |
| `--token` | GitHub personal access token |

---

## mcp Command

```bash
opencode mcp [command]
```

**Subcommands:**

| Command | Description |
|---------|-------------|
| `add` | Add an MCP server to configuration |
| `list` / `ls` | List all configured MCP servers with status |
| `auth [name]` | Authenticate with OAuth-enabled MCP server |
| `auth list` / `auth ls` | List OAuth-capable servers and auth status |
| `logout [name]` | Remove OAuth credentials for an MCP server |
| `debug <name>` | Debug OAuth connection issues |

---

## models Command

```bash
opencode models [provider]
```

**Flags:**

| Flag | Description |
|------|-------------|
| `--refresh` | Refresh models cache from models.dev |
| `--verbose` | Show metadata like costs |

```bash
opencode models              # All providers
opencode models anthropic    # Filter by provider
opencode models --refresh    # Update cache
opencode models --verbose    # Show costs
```

---

## run Command

```bash
opencode run [message..]
```

Run OpenCode in non-interactive mode.

**Flags:**

| Flag | Short | Description |
|------|-------|-------------|
| `--command` | | The command to run |
| `--continue` | `-c` | Continue the last session |
| `--session` | `-s` | Session ID to continue |
| `--fork` | | Fork the session when continuing |
| `--share` | | Share the session |
| `--model` | `-m` | Model to use (provider/model) |
| `--agent` | | Agent to use |
| `--file` | `-f` | File(s) to attach to message |
| `--format` | | Output format: default or json |
| `--title` | | Title for the session |
| `--attach` | | Attach to running opencode server |
| `--port` | | Port for local server |

```bash
# Simple query
opencode run "Explain the use of context in Go"

# Attach to running server
opencode serve
# In another terminal:
opencode run --attach http://localhost:4096 "Explain async/await"

# With file attachment
opencode run -f src/index.ts "Review this file"

# JSON output for scripting
opencode run --format json "List all TypeScript files"
```

---

## serve Command

```bash
opencode serve
```

Start a headless OpenCode server for API access.

**Flags:**

| Flag | Description |
|------|-------------|
| `--port` | Port to listen on (default: 4096) |
| `--hostname` | Hostname to listen on |
| `--mdns` | Enable mDNS discovery |
| `--cors` | Additional browser origins for CORS |

**Authentication:**

```bash
OPENCODE_SERVER_PASSWORD=your-password opencode serve
```

---

## session Command

```bash
opencode session [command]
```

**Subcommands:**

| Command | Description |
|---------|-------------|
| `list` | List all OpenCode sessions |

**Flags for `list`:**

| Flag | Short | Description |
|------|-------|-------------|
| `--max-count` | `-n` | Limit to N most recent sessions |
| `--format` | | Output format: table or json |

---

## stats Command

```bash
opencode stats
```

Show token usage and cost statistics.

**Flags:**

| Flag | Description |
|------|-------------|
| `--days` | Show stats for last N days |
| `--tools` | Number of tools to show |
| `--models` | Show model usage breakdown |
| `--project` | Filter by project |

---

## export Command

```bash
opencode export [sessionID]
```

Export session data as JSON.

---

## import Command

```bash
opencode import <file>
```

```bash
opencode import session.json
opencode import https://opncd.ai/s/abc123
```

---

## web Command

```bash
opencode web
```

Start headless server with web interface.

**Flags:**

| Flag | Description |
|------|-------------|
| `--port` | Port to listen on |
| `--hostname` | Hostname to listen on |
| `--mdns` | Enable mDNS discovery |
| `--cors` | Additional browser origins |

---

## acp Command

```bash
opencode acp
```

Start an ACP (Agent Client Protocol) server.

**Flags:**

| Flag | Description |
|------|-------------|
| `--cwd` | Working directory |
| `--port` | Port to listen on |
| `--hostname` | Hostname to listen on |

---

## uninstall Command

```bash
opencode uninstall
```

**Flags:**

| Flag | Short | Description |
|------|-------|-------------|
| `--keep-config` | `-c` | Keep configuration files |
| `--keep-data` | `-d` | Keep session data and snapshots |
| `--dry-run` | | Show what would be removed |
| `--force` | `-f` | Skip confirmation prompts |

---

## upgrade Command

```bash
opencode upgrade [target]
```

```bash
opencode upgrade           # Latest version
opencode upgrade v1.2.15   # Specific version
```

**Flags:**

| Flag | Short | Description |
|------|-------|-------------|
| `--method` | `-m` | Installation method (curl, npm, pnpm, bun, brew) |

---

## Related Files

- [CLI.md](./CLI.md) - Full CLI reference
- [SDK.md](./SDK.md) - SDK for programmatic access
- [Server.md](./Server.md) - Server configuration

---

## Citations

- OpenCode CLI Docs: https://opencode.ai/docs/cli
