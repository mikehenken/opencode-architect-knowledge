# OpenCode LSP Integration

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/tools

---

## Overview

OpenCode has built-in LSP (Language Server Protocol) support for code intelligence features. The LSP tool is experimental and must be enabled explicitly.

---

## Enabling LSP Tool

```bash
OPENCODE_EXPERIMENTAL_LSP_TOOL=true opencode
```

Or set in environment:

```bash
export OPENCODE_EXPERIMENTAL_LSP_TOOL=true
```

---

## Supported Operations

| Operation | Description |
|-----------|-------------|
| `goToDefinition` | Navigate to symbol definition |
| `findReferences` | Find all references to symbol |
| `hover` | Get hover information |
| `documentSymbol` | List symbols in document |
| `workspaceSymbol` | Search symbols in workspace |
| `goToImplementation` | Navigate to implementation |
| `prepareCallHierarchy` | Prepare call hierarchy for symbol |
| `incomingCalls` | Get incoming calls for symbol |
| `outgoingCalls` | Get outgoing calls from symbol |

---

## Permission Configuration

```json
{
  "permission": {
    "lsp": "allow"
  }
}
```

---

## LSP Type Checking

Enable experimental LSP type checking:

```bash
OPENCODE_EXPERIMENTAL_LSP_TY=true opencode
```

---

## Automatic LSP Downloads

OpenCode automatically downloads LSP servers for supported languages.

### Disable Automatic Downloads

```bash
OPENCODE_DISABLE_LSP_DOWNLOAD=true opencode
```

---

## LSP Events

### Available LSP Events

- `lsp.client.diagnostics` - LSP diagnostics received
- `lsp.updated` - LSP state updated

These events can be used in plugins for custom behavior.

---

## Language Support

OpenCode supports LSP servers for common languages including:
- TypeScript/JavaScript
- Python
- Go
- Rust
- And others through language server installation

---

## Related Files

- [Tools.md](./Tools.md) - Tool configuration
- [Plugins.md](./Plugins.md) - Plugin events
- [Permissions.md](./Permissions.md) - Permission system

---

## Citations

- OpenCode Tools Docs: https://opencode.ai/docs/tools
