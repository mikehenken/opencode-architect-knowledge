# OpenCode Plugins Reference

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/plugins

---

## Plugin Locations

| Type | Location |
|------|----------|
| Project-level | `.opencode/plugins/` |
| Global | `~/.config/opencode/plugins/` |

---

## Plugin Context

```typescript
interface PluginContext {
  project: Project;      // Current project information
  directory: string;     // Current working directory
  worktree: string;      // Git worktree path
  client: OpenCodeClient; // SDK client for AI interaction
  $: BunShell;           // Bun's shell API for commands
}
```

---

## Hook System

```typescript
export const MyPlugin = async (ctx) => {
  return {
    "tool.execute.before": async (input, output) => {
      // Runs before tool execution
    },
    "tool.execute.after": async (input, output) => {
      // Runs after tool execution
    },
    event: async ({ event }) => {
      // Handles various events
    }
  }
}
```

---

## Plugin Development

### Basic Plugin Structure

```javascript
// .opencode/plugins/my-plugin.js
export const MyPlugin = async ({ project, client, $, directory, worktree }) => {
  console.log("Plugin initialized!")

  return {
    // Hook implementations
  }
}
```

### TypeScript Support

```typescript
import type { Plugin } from "@opencode-ai/plugin"

export const MyPlugin: Plugin = async ({ project, client, $, directory, worktree }) => {
  return {
    // Type-safe hook implementations
  }
}
```

### Package Dependencies

```json
// .opencode/package.json
{
  "dependencies": {
    "shescape": "^2.1.0"
  }
}
```

OpenCode runs `bun install` at startup to install these dependencies.

---

## Custom Tools via Plugins

```typescript
import { type Plugin, tool } from "@opencode-ai/plugin"

export const CustomToolsPlugin: Plugin = async (ctx) => {
  return {
    tool: {
      mytool: tool({
        description: "This is a custom tool",
        args: {
          foo: tool.schema.string(),
        },
        async execute(args, context) {
          const { directory, worktree } = context
          return `Hello ${args.foo} from ${directory}`
        },
      }),
    },
  }
}
```

---

## Plugin Installation

### From npm

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": [
    "opencode-helicone-session",
    "opencode-wakatime",
    "@my-org/custom-plugin"
  ]
}
```

### From Local Files

```
.opencode/plugins/
├── my-plugin.ts
├── another-plugin.js
└── notification-plugin.ts
```

---

## Available Plugin Events

### Command Events
- `command.executed` - Fired when a command is executed

### File Events
- `file.edited` - Fired when a file is edited
- `file.watcher.updated` - Fired when file watcher detects changes

### Installation Events
- `installation.updated` - Fired when installation is updated

### LSP Events
- `lsp.client.diagnostics` - LSP diagnostics received
- `lsp.updated` - LSP state updated

### Message Events
- `message.part.removed` - Message part removed
- `message.part.updated` - Message part updated
- `message.removed` - Message removed
- `message.updated` - Message updated

### Permission Events
- `permission.asked` - Permission requested
- `permission.replied` - Permission response received

### Server Events
- `server.connected` - Server connection established

### Session Events
- `session.created` - New session created
- `session.compacted` - Session context compacted
- `session.deleted` - Session deleted
- `session.diff` - Session diff available
- `session.error` - Session error occurred
- `session.idle` - Session idle
- `session.status` - Session status changed
- `session.updated` - Session updated

### Todo Events
- `todo.updated` - Todo list updated

### Shell Events
- `shell.env` - Shell environment access

### Tool Events
- `tool.execute.after` - After tool execution
- `tool.execute.before` - Before tool execution

### TUI Events
- `tui.prompt.append` - Text appended to prompt
- `tui.command.execute` - Command executed in TUI
- `tui.toast.show` - Toast shown in TUI

---

## Official Plugins

| Plugin | Description |
|--------|-------------|
| opencode-daytona | Run OpenCode sessions in isolated Daytona sandboxes |
| opencode-helicone-session | Inject Helicone session headers for request grouping |
| opencode-type-inject | Auto-inject TypeScript/Svelte types into file reads |
| opencode-openai-codex-auth | Use ChatGPT Plus/Pro subscription instead of API credits |
| opencode-gemini-auth | Use existing Gemini plan instead of API billing |
| opencode-antigravity-auth | Use Antigravity's free models |
| opencode-devcontainers | Multi-branch devcontainer isolation |
| opencode-google-antigravity-auth | Google Antigravity OAuth with Google Search support |
| opencode-dynamic-context-pruning | Optimize token usage by pruning obsolete outputs |
| opencode-websearch-cited | Native websearch with Google grounded style |
| opencode-pty | Background processes in PTY with interactive input |
| opencode-shell-strategy | Instructions for non-interactive shell commands |
| opencode-wakatime | Track OpenCode usage with Wakatime |
| opencode-md-table-formatter | Clean up markdown tables from LLMs |
| opencode-morph-fast-apply | 10x faster code editing with Morph Fast Apply |
| oh-my-opencode | Background agents, LSP/AST/MCP tools, curated agents |
| opencode-notificator | Desktop notifications and sound alerts |
| opencode-notifier | Notifications for permission, completion, error events |
| opencode-zellij-namer | Auto Zellij session naming based on context |
| opencode-skillful | Lazy load prompts with skill discovery |
| opencode-supermemory | Persistent memory across sessions |
| @plannotator/opencode | Interactive plan review UI |
| @openspoon/subtask2 | Orchestration system with granular flow control |
| opencode-scheduler | Schedule recurring jobs with launchd/systemd |
| micode | Structured Brainstorm → Plan → Implement workflow |
| octto | Interactive browser UI for AI brainstorming |
| opencode-background-agents | Claude Code-style background agents |
| opencode-notify | Native OS notifications |
| opencode-workspace | Multi-agent orchestration harness |
| opencode-worktree | Zero-friction git worktrees |

---

## Related Files

- [SDK.md](./SDK.md) - SDK for programmatic access
- [Server.md](./Server.md) - Server configuration
- [Tools.md](./Tools.md) - Built-in and custom tools

---

## Citations

- OpenCode Plugins Docs: https://opencode.ai/docs/plugins
- @opencode-ai/plugin: https://www.npmjs.com/package/@opencode-ai/plugin
- Plugin Template: https://github.com/zenobi-us/opencode-plugin-template
