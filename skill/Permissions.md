# OpenCode Permissions System

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/permissions

---

## Permission Actions

| Action | Behavior |
|--------|----------|
| `"allow"` | Run without approval |
| `"ask"` | Prompt for approval |
| `"deny"` | Block the action |

---

## Configuration

### Basic Configuration

```json
{
  "permission": {
    "*": "ask",
    "bash": "allow",
    "edit": "deny"
  }
}
```

### Granular Rules

```json
{
  "permission": {
    "bash": {
      "*": "ask",
      "git *": "allow",
      "npm *": "allow",
      "rm *": "deny",
      "grep *": "allow"
    },
    "edit": {
      "*": "deny",
      "packages/web/src/content/docs/*.mdx": "allow"
    }
  }
}
```

Rules are evaluated by pattern match, with the **last matching rule winning**.

---

## Wildcards

- `*` matches zero or more of any character
- `?` matches exactly one character

---

## Available Permissions

| Permission | Description |
|------------|-------------|
| `read` | Reading files (matches file path) |
| `edit` | All file modifications |
| `glob` | File globbing |
| `grep` | Content search |
| `list` | Directory listing |
| `bash` | Shell commands |
| `task` | Subagent invocation |
| `skill` | Skill loading |
| `lsp` | LSP queries |
| `todoread`/`todowrite` | Todo operations |
| `webfetch` | URL fetching |
| `websearch`/`codesearch` | Search queries |
| `external_directory` | Paths outside project |
| `doom_loop` | Repeated identical tool calls |

---

## Defaults

- Most permissions default to `"allow"`
- `doom_loop` and `external_directory` default to `"ask"`
- `.env` files denied by default for `read`

---

## Doom Loop Protection

Automatic safety mechanism that triggers when the same tool call repeats 3 times with identical input. Default: `"ask"`.

---

## External Directory Permission

Permission check triggered when tools access paths outside the project working directory. Default: `"ask"`.

```json
{
  "permission": {
    "external_directory": {
      "~/projects/personal/**": "allow"
    }
  }
}
```

---

## Per-Agent Overrides

### For Custom Agents (in agent frontmatter)

```markdown
---
permission:
  bash:
    "*": "deny"
    "git status*": "allow"
---
```

### For Built-in Agents (in opencode.json)

```json
{
  "agent": {
    "plan": {
      "permission": {
        "edit": "deny",
        "bash": "deny"
      }
    }
  }
}
```

---

## Security Hardening Example

```json
{
  "permission": {
    "*": "ask",
    "read": "allow",
    "grep": "allow",
    "glob": "allow",
    "bash": {
      "*": "deny",
      "git status*": "allow",
      "git diff*": "allow",
      "npm run*": "ask"
    },
    "external_directory": {
      "~/projects/personal/**": "allow"
    }
  }
}
```

---

## Troubleshooting

### Tool Not Available Despite Configuration

- Check permission patterns
- Verify agent-specific overrides
- Review global vs agent permissions

### Silent Permission Denials

- Unknown keys in permission block are ignored
- Verify correct key names
- Use JSON schema validation

---

## Related Files

- [Tools.md](./Tools.md) - Tool configuration
- [Agents.md](./Agents.md) - Agent configuration
- [Skills.md](./Skills.md) - Skill permissions

---

## Citations

- OpenCode Permissions Docs: https://opencode.ai/docs/permissions
- opencode.json Schema: https://opencode.ai/config.json
