# OpenCode SDK Reference

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/sdk

---

## Installation

```bash
npm install @opencode-ai/sdk
```

**npm Package Details:**
- Package: `@opencode-ai/sdk`
- Version: 1.2.15
- License: MIT
- Weekly Downloads: 2,038,531
- Unpacked Size: 461 kB
- Total Files: 73

---

## Creating a Client

### Full Instance (Server + Client)

```typescript
import { createOpencode } from "@opencode-ai/sdk"

const { client, server } = await createOpencode({
  hostname: "127.0.0.1",
  port: 4096,
  config: {
    model: "anthropic/claude-3-5-sonnet-20241022",
  },
})

console.log(`Server running at ${server.url}`)

// Use client for operations
const health = await client.global.health()
console.log(health.data.version)

// Clean up
server.close()
```

### Client-Only (Connect to Existing Server)

```typescript
import { createOpencodeClient } from "@opencode-ai/sdk"

const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
})
```

---

## Client Options

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `baseUrl` | `string` | URL of the server | `http://localhost:4096` |
| `fetch` | `function` | Custom fetch implementation | `globalThis.fetch` |
| `parseAs` | `string` | Response parsing method | `auto` |
| `responseStyle` | `string` | Return style: `data` or `fields` | `fields` |
| `throwOnError` | `boolean` | Throw errors instead of return | `false` |

## createOpencode Options

| Option | Type | Description | Default |
|--------|------|-------------|---------|
| `hostname` | `string` | Server hostname | `127.0.0.1` |
| `port` | `number` | Server port | `4096` |
| `signal` | `AbortSignal` | Abort signal for cancellation | `undefined` |
| `timeout` | `number` | Timeout in ms for server start | `5000` |
| `config` | `Config` | Configuration object | `{}` |

---

## TypeScript Types

```typescript
import type { Session, Message, Part, Agent, Project, Config } from "@opencode-ai/sdk"
```

All types are generated from the server's OpenAPI specification.

---

## Error Handling

```typescript
try {
  await client.session.get({ path: { id: "invalid-id" } })
} catch (error) {
  console.error("Failed to get session:", (error as Error).message)
}
```

---

## API Methods

### Global API

| Method | Description | Response |
|--------|-------------|----------|
| `global.health()` | Check server health and version | `{ healthy: true, version: string }` |

```typescript
const health = await client.global.health()
console.log(health.data.version)
```

### App API

| Method | Description | Response |
|--------|-------------|----------|
| `app.log()` | Write a log entry | `boolean` |
| `app.agents()` | List all available agents | `Agent[]` |

```typescript
// Write a log entry
await client.app.log({
  body: {
    service: "my-app",
    level: "info",
    message: "Operation completed",
  },
})

// List available agents
const agents = await client.app.agents()
```

### Project API

| Method | Description | Response |
|--------|-------------|----------|
| `project.list()` | List all projects | `Project[]` |
| `project.current()` | Get current project | `Project` |

```typescript
const projects = await client.project.list()
const current = await client.project.current()
```

### Path API

| Method | Description | Response |
|--------|-------------|----------|
| `path.get()` | Get current path | `Path` |

### Config API

| Method | Description | Response |
|--------|-------------|----------|
| `config.get()` | Get config info | `Config` |
| `config.providers()` | List providers and default models | `{ providers: Provider[], default: {...} }` |

```typescript
const config = await client.config.get()
const { providers, default: defaults } = await client.config.providers()
```

### Session API

| Method | Description | Notes |
|--------|-------------|-------|
| `session.list()` | List sessions | Returns `Session[]` |
| `session.get({ path })` | Get session | Returns `Session` |
| `session.children({ path })` | List child sessions | Returns `Session[]` |
| `session.create({ body })` | Create session | Returns `Session` |
| `session.delete({ path })` | Delete session | Returns `boolean` |
| `session.update({ path, body })` | Update session | Returns `Session` |
| `session.init({ path, body })` | Create `AGENTS.md` | Returns `boolean` |
| `session.abort({ path })` | Abort running session | Returns `boolean` |
| `session.share({ path })` | Share session | Returns `Session` |
| `session.unshare({ path })` | Unshare session | Returns `Session` |
| `session.summarize({ path, body })` | Summarize session | Returns `boolean` |
| `session.messages({ path })` | List messages | Returns `{ info, parts }[]` |
| `session.message({ path })` | Get message details | Returns `{ info, parts }` |
| `session.prompt({ path, body })` | Send prompt | Returns `AssistantMessage` |
| `session.command({ path, body })` | Execute slash command | Returns `{ info, parts }` |
| `session.shell({ path, body })` | Run shell command | Returns `AssistantMessage` |
| `session.revert({ path, body })` | Revert message | Returns `Session` |
| `session.unrevert({ path })` | Restore reverted | Returns `Session` |

```typescript
// Create and manage sessions
const session = await client.session.create({
  body: { title: "My session" },
})

// Send a prompt
const result = await client.session.prompt({
  path: { id: session.id },
  body: {
    model: { providerID: "anthropic", modelID: "claude-3-5-sonnet-20241022" },
    parts: [{ type: "text", text: "Hello!" }],
  },
})

// Inject context without triggering AI response
await client.session.prompt({
  path: { id: session.id },
  body: {
    noReply: true,
    parts: [{ type: "text", text: "You are a helpful assistant." }],
  },
})
```

### Structured Output

```typescript
const result = await client.session.prompt({
  path: { id: sessionId },
  body: {
    parts: [{ type: "text", text: "Research Anthropic and provide company info" }],
    format: {
      type: "json_schema",
      schema: {
        type: "object",
        properties: {
          company: { type: "string", description: "Company name" },
          founded: { type: "number", description: "Year founded" },
          products: {
            type: "array",
            items: { type: "string" },
            description: "Main products",
          },
        },
        required: ["company", "founded"],
      },
    },
  },
})

// Access structured output
console.log(result.data.info.structured_output)
// { company: "Anthropic", founded: 2021, products: ["Claude", "Claude API"] }
```

### File API

| Method | Description | Response |
|--------|-------------|----------|
| `find.text({ query })` | Search text in files | Array of match objects |
| `find.files({ query })` | Find files by name | `string[]` (paths) |
| `find.symbols({ query })` | Find workspace symbols | `Symbol[]` |
| `file.read({ query })` | Read a file | `{ type, content }` |
| `file.status({ query? })` | Get file status | `File[]` |

**find.files Query Parameters:**
- `query`: Search string (required)
- `type`: `"file"` or `"directory"`
- `directory`: Override project root
- `limit`: Max results (1–200)

```typescript
// Search text
const textResults = await client.find.text({
  query: { pattern: "function.*opencode" },
})

// Find files
const files = await client.find.files({
  query: { query: "*.ts", type: "file" },
})

// Find directories
const directories = await client.find.files({
  query: { query: "packages", type: "directory", limit: 20 },
})

// Read file
const content = await client.file.read({
  query: { path: "src/index.ts" },
})
```

### TUI API

| Method | Description | Response |
|--------|-------------|----------|
| `tui.appendPrompt({ body })` | Append text to prompt | `boolean` |
| `tui.openHelp()` | Open help dialog | `boolean` |
| `tui.openSessions()` | Open session selector | `boolean` |
| `tui.openThemes()` | Open theme selector | `boolean` |
| `tui.openModels()` | Open model selector | `boolean` |
| `tui.submitPrompt()` | Submit current prompt | `boolean` |
| `tui.clearPrompt()` | Clear prompt | `boolean` |
| `tui.executeCommand({ body })` | Execute command | `boolean` |
| `tui.showToast({ body })` | Show toast notification | `boolean` |

```typescript
await client.tui.appendPrompt({
  body: { text: "Add this to prompt" },
})

await client.tui.showToast({
  body: { message: "Task completed", variant: "success" },
})
```

### Auth API

| Method | Description | Response |
|--------|-------------|----------|
| `auth.set({ ... })` | Set authentication credentials | `boolean` |

```typescript
await client.auth.set({
  path: { id: "anthropic" },
  body: { type: "api", key: "your-api-key" },
})
```

### Events API

| Method | Description | Response |
|--------|-------------|----------|
| `event.subscribe()` | Server-sent events stream | Event stream |

```typescript
const events = await client.event.subscribe()
for await (const event of events.stream) {
  console.log("Event:", event.type, event.properties)
}
```

---

## Usage Patterns

### Basic Integration

```typescript
import { createOpencode } from "@opencode-ai/sdk"

async function main() {
  const { client, server } = await createOpencode({
    port: 4096,
    config: {
      model: "anthropic/claude-sonnet-4-5",
    },
  })

  // Create session
  const session = await client.session.create({
    body: { title: "Code Review" },
  })

  // Send prompt
  const response = await client.session.prompt({
    path: { id: session.id },
    body: {
      parts: [{ type: "text", text: "Review this code for security issues" }],
    },
  })

  console.log(response.data.info)
  
  server.close()
}
```

### Multi-Step Workflow

```typescript
import { createOpencodeClient } from "@opencode-ai/sdk"

const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
})

async function analyzeCodebase() {
  // 1. Find TypeScript files
  const files = await client.find.files({
    query: { query: "*.ts", type: "file", limit: 50 },
  })

  // 2. Create analysis session
  const session = await client.session.create({
    body: { title: "Codebase Analysis" },
  })

  // 3. Analyze each file
  for (const file of files.data) {
    const content = await client.file.read({
      query: { path: file },
    })

    await client.session.prompt({
      path: { id: session.data.id },
      body: {
        noReply: true,
        parts: [
          { type: "text", text: `File: ${file}` },
          { type: "text", text: content.data.content },
        ],
      },
    })
  }

  // 4. Get summary
  const summary = await client.session.prompt({
    path: { id: session.data.id },
    body: {
      parts: [{ type: "text", text: "Summarize the codebase structure" }],
    },
  })

  return summary
}
```

### Plugin Development Pattern

```typescript
import type { Plugin } from "@opencode-ai/plugin"

export const MyPlugin: Plugin = async ({ client, $, directory }) => {
  // Subscribe to session events
  const events = await client.event.subscribe()
  
  for await (const event of events.stream) {
    if (event.type === "session.idle") {
      await client.tui.showToast({
        body: {
          message: "Session completed!",
          variant: "success",
        },
      })
    }
  }

  return {
    "tool.execute.before": async (input, output) => {
      // Intercept tool calls
      if (input.tool === "bash") {
        console.log("Bash command:", output.args.command)
      }
    },
  }
}
```

---

## Related Files

- [CLI.md](./CLI.md) - Command line interface
- [Server.md](./Server.md) - Server configuration
- [Plugins.md](./Plugins.md) - Plugin development

---

## Citations

- OpenCode SDK Docs: https://opencode.ai/docs/sdk
- npm Package: https://www.npmjs.com/package/@opencode-ai/sdk
- @opencode-ai/plugin: https://www.npmjs.com/package/@opencode-ai/plugin
