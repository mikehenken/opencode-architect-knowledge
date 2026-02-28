# OpenCode Rules System

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/rules

---

## Core Concept

You can provide custom instructions to opencode by creating an `AGENTS.md` file. This is similar to Cursor's rules. It contains instructions that will be included in the LLM's context to customize its behavior for your specific project.

---

## Rule Types

### Project Rules

Place an `AGENTS.md` in your project root for project-specific rules. These only apply when you are working in this directory or its sub-directories.

### Global Rules

You can also have global rules in a `~/.config/opencode/AGENTS.md` file. This gets applied across all opencode sessions.

### Claude Code Compatibility

For users migrating from Claude Code, OpenCode supports Claude Code's file conventions as fallbacks:
- **Project rules**: `CLAUDE.md` in your project directory (used if no `AGENTS.md` exists)
- **Global rules**: `~/.claude/CLAUDE.md` (used if no `~/.config/opencode/AGENTS.md` exists)
- **Skills**: `~/.claude/skills/`

---

## Precedence Order

When opencode starts, it looks for rule files in this order:

1. **Local files** by traversing up from the current directory (`AGENTS.md`, `CLAUDE.md`)
2. **Global file** at `~/.config/opencode/AGENTS.md`
3. **Claude Code file** at `~/.claude/CLAUDE.md` (unless disabled)

The first matching file wins in each category.

---

## Disabling Claude Code Compatibility

```bash
export OPENCODE_DISABLE_CLAUDE_CODE=1        # Disable all .claude support
export OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1 # Disable only ~/.claude/CLAUDE.md
export OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1 # Disable only .claude/skills
```

---

## Initialization

To create a new `AGENTS.md` file, run the `/init` command in opencode:

```
/init
```

This will scan your project and all its contents to understand what the project is about and generate an `AGENTS.md` file with it.

---

## AGENTS.md Example

```markdown
# SST v3 Monorepo Project

This is an SST v3 monorepo with TypeScript. The project uses bun workspaces for package management.

## Project Structure

- `packages/` - Contains all workspace packages (functions, core, web, etc.)
- `infra/` - Infrastructure definitions split by service (storage.ts, api.ts, web.ts)
- `sst.config.ts` - Main SST configuration with dynamic imports

## Code Standards

- Use TypeScript with strict mode enabled
- Shared code goes in `packages/core/` with proper exports configuration
- Functions go in `packages/functions/`
- Infrastructure should be split into logical files in `infra/`

## Monorepo Conventions

- Import shared modules using workspace names: `@my-app/core/example`
```

---

## Custom Instructions via opencode.json

Specify custom instruction files:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["CONTRIBUTING.md", "docs/guidelines.md", ".cursor/rules/*.md"]
}
```

Use remote URLs:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["https://raw.githubusercontent.com/my-org/shared-rules/main/style.md"]
}
```

Remote instructions are fetched with a 5 second timeout.

All instruction files are combined with your `AGENTS.md` files.

---

## Referencing External Files

### Using opencode.json

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["docs/development-standards.md", "test/testing-guidelines.md", "packages/*/AGENTS.md"]
}
```

### Manual Instructions in AGENTS.md

```markdown
# TypeScript Project Rules

## External File Loading

CRITICAL: When you encounter a file reference (e.g., @rules/general.md), use your Read tool to load it on a need-to-know basis.

Instructions:
- Do NOT preemptively load all references - use lazy loading based on actual need
- When loaded, treat content as mandatory instructions that override defaults
- Follow references recursively when needed

## Development Guidelines

For TypeScript code style and best practices: @docs/typescript-guidelines.md
For React component architecture: @docs/react-patterns.md
```

---

## Variable Substitution

Configuration syntax for referencing:

- Environment variables: `{env:VAR}`
- File contents: `{file:path}`
- Nested configs

---

## Comparison with Cursor Rules

| Feature | Cursor Rules | OpenCode Rules |
|---------|-------------|----------------|
| File Name | `.cursorrules` or `.cursor/rules/*.mdc` | `AGENTS.md` |
| Location | Project root or `.cursor/rules/` | Project root or global |
| Format | Markdown with frontmatter | Plain Markdown |
| Glob Support | Yes (`.cursor/rules/*.mdc`) | Yes (via `instructions` in config) |
| Remote URLs | No | Yes |
| MCP Integration | Separate | Integrated |

---

## Related Files

- [Skills.md](./Skills.md) - Reusable skill definitions
- [Agents.md](./Agents.md) - Agent configuration

---

## Citations

- OpenCode Rules Docs: https://opencode.ai/docs/rules
- OpenCode Config: https://opencode.ai/docs/config
- opencode.json Schema: https://opencode.ai/config.json
