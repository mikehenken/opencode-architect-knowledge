# OpenCode Tools Reference

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/tools

---

## Built-in Tools

OpenCode includes 15 built-in tools:

| Tool | Description | Permission Key | Experimental |
|------|-------------|----------------|--------------|
| `bash` | Execute shell commands | `bash` | No |
| `edit` | Modify files via string replacement | `edit` | No |
| `write` | Create/overwrite files | `edit` | No |
| `read` | Read file contents | `read` | No |
| `grep` | Search file contents with regex | `grep` | No |
| `glob` | Find files by glob pattern | `glob` | No |
| `list` | List directory contents | `list` | No |
| `lsp` | Interact with LSP servers | `lsp` | Yes |
| `patch` | Apply patch files | `edit` | No |
| `skill` | Load skill files (SKILL.md) | `skill` | No |
| `todowrite` | Manage todo lists | `todowrite` | No |
| `todoread` | Read todo lists | `todoread` | No |
| `webfetch` | Fetch web content | `webfetch` | No |
| `websearch` | Web search via Exa AI | `websearch` | No |
| `question` | Ask user questions | `question` | No |

---

## Tool Details

### bash

Execute shell commands in your project environment.

```json
{
  "permission": {
    "bash": "allow"
  }
}
```

### edit

Modify existing files using exact string replacements. Primary way LLM modifies code.

```json
{
  "permission": {
    "edit": "allow"
  }
}
```

### write

Create new files or overwrite existing ones.

**Note:** Controlled by `edit` permission (shared with edit).

### read

Read file contents from your codebase.

```json
{
  "permission": {
    "read": "allow"
  }
}
```

### grep

Search file contents using regular expressions. Uses ripgrep under the hood.

```json
{
  "permission": {
    "grep": "allow"
  }
}
```

### glob

Find files using glob patterns. Uses ripgrep under the hood.

```json
{
  "permission": {
    "glob": "allow"
  }
}
```

### list

List directory contents.

```json
{
  "permission": {
    "list": "allow"
  }
}
```

### lsp (experimental)

Interact with LSP servers for code intelligence.

**Enable:** `OPENCODE_EXPERIMENTAL_LSP_TOOL=true`

Supported operations:
- `goToDefinition`
- `findReferences`
- `hover`
- `documentSymbol`
- `workspaceSymbol`
- `goToImplementation`
- `prepareCallHierarchy`
- `incomingCalls`
- `outgoingCalls`

```json
{
  "permission": {
    "lsp": "allow"
  }
}
```

### patch

Apply patches to files. Controlled by `edit` permission.

### skill

Load a skill file. Controlled by `skill` permission.

### todowrite

Manage todo lists during coding sessions. Disabled for subagents by default.

### todoread

Read todo list state. Disabled for subagents by default.

### webfetch

Fetch web content.

```json
{
  "permission": {
    "webfetch": "allow"
  }
}
```

### websearch

Web search using Exa AI. Requires `OPENCODE_ENABLE_EXA=true`.

**Enable:**

```bash
OPENCODE_ENABLE_EXA=1 opencode
```

No API key required—connects to Exa AI hosted MCP service.

### question

Ask users questions during execution. Useful for:
- Gathering user preferences or requirements
- Clarifying ambiguous instructions
- Getting decisions on implementation choices

---

## Tool Internals

Tools like `grep`, `glob`, and `list` use ripgrep under the hood. They respect `.gitignore` patterns by default.

### Ignore Patterns Override

Create `.ignore` file to include files normally excluded:

```ignore
!node_modules/
!dist/
!build/
```

---

## Custom Tools

### Location

- Project-level: `.opencode/tools/`
- Global: `~/.config/opencode/tools/`

### Basic Structure

```typescript
import { tool } from "@opencode-ai/plugin"

export default tool({
  description: "Query the project database",
  args: {
    query: tool.schema.string().describe("SQL query to execute"),
  },
  async execute(args) {
    // Your database logic here
    return `Executed query: ${args.query}`
  },
})
```

The filename becomes the tool name.

### Multiple Tools Per File

```typescript
import { tool } from "@opencode-ai/plugin"

export const add = tool({
  description: "Add two numbers",
  args: {
    a: tool.schema.number().describe("First number"),
    b: tool.schema.number().describe("Second number"),
  },
  async execute(args) {
    return args.a + args.b
  },
})

export const multiply = tool({
  description: "Multiply two numbers",
  args: {
    a: tool.schema.number().describe("First number"),
    b: tool.schema.number().describe("Second number"),
  },
  async execute(args) {
    return args.a * args.b
  },
})
```

**Naming:** `<filename>_<exportname>`

### Context Access

```typescript
import { tool } from "@opencode-ai/plugin"

export default tool({
  description: "Get project information",
  args: {},
  async execute(args, context) {
    const { agent, sessionID, messageID, directory, worktree } = context
    return `Agent: ${agent}, Session: ${sessionID}, Directory: ${directory}`
  },
})
```

### Python Tool Example

**Python Script** (`.opencode/tools/add.py`):

```python
import sys

a = int(sys.argv[1])
b = int(sys.argv[2])
print(a + b)
```

**Tool Definition** (`.opencode/tools/python-add.ts`):

```typescript
import { tool } from "@opencode-ai/plugin"
import path from "path"

export default tool({
  description: "Add two numbers using Python",
  args: {
    a: tool.schema.number().describe("First number"),
    b: tool.schema.number().describe("Second number"),
  },
  async execute(args, context) {
    const script = path.join(context.worktree, ".opencode/tools/add.py")
    const result = await Bun.$`python3 ${script} ${args.a} ${args.b}`.text()
    return result.trim()
  },
})
```

### Overriding Built-in Tools

Custom tools with the same name as built-in tools override the built-in version.

---

## Related Files

- [Permissions.md](./Permissions.md) - Permission system
- [Plugins.md](./Plugins.md) - Plugin development
- [LSP.md](./LSP.md) - LSP integration

---

## Citations

- OpenCode Tools Docs: https://opencode.ai/docs/tools
- OpenCode Custom Tools: https://opencode.ai/docs/custom-tools
- Ripgrep: https://github.com/BurntSushi/ripgrep
