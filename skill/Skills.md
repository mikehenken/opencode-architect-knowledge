# OpenCode Skills System

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/skills

---

## Overview

Agent skills let OpenCode discover reusable instructions from your repo or home directory. Skills are loaded on-demand via the native `skill` tool—agents see available skills and can load the full content when needed.

---

## SKILL.md Format

Each `SKILL.md` must start with YAML frontmatter:

```markdown
---
name: git-release
description: Create consistent releases and changelogs
license: MIT
compatibility: opencode
metadata:
  audience: maintainers
  workflow: github
---

## What I do

- Draft release notes from merged PRs
- Propose a version bump
- Provide a copy-pasteable `gh release create` command

## When to use me

Use this when you are preparing a tagged release.
Ask clarifying questions if the target versioning scheme is unclear.
```

---

## Frontmatter Requirements

### Required Fields

- `name` (1-64 characters, lowercase alphanumeric with single hyphen separators, no consecutive `--`)
- `description` (1-1024 characters)

### Optional Fields

- `license`
- `compatibility`
- `metadata` (string-to-string map)

---

## Name Validation Rules

- 1-64 characters
- Lowercase alphanumeric with single hyphen separators
- Cannot start or end with `-`
- Cannot contain consecutive `--`
- Must match the directory name

**Regex:** `^[a-z0-9]+(-[a-z0-9]+)*$`

---

## Skill Directory Locations

OpenCode searches these locations:

- Project config: `.opencode/skills/<name>/SKILL.md`
- Global config: `~/.config/opencode/skills/<name>/SKILL.md`
- Project Claude-compatible: `.claude/skills/<name>/SKILL.md`
- Global Claude-compatible: `~/.claude/skills/<name>/SKILL.md`
- Project agent-compatible: `.agents/skills/<name>/SKILL.md`
- Global agent-compatible: `~/.agents/skills/<name>/SKILL.md`

---

## Discovery Algorithm

For project-local paths, OpenCode walks up from your current working directory until it reaches the git worktree. It loads any matching `skills/*/SKILL.md` in `.opencode/` and any matching `.claude/skills/*/SKILL.md` or `.agents/skills/*/SKILL.md` along the way.

Global definitions are also loaded from `~/.config/opencode/skills/*/SKILL.md`, `~/.claude/skills/*/SKILL.md`, and `~/.agents/skills/*/SKILL.md`.

---

## Directory Structure Example

```
project/
├── .opencode/
│   └── skills/
│       ├── git-release/
│       │   ├── SKILL.md
│       │   └── templates/
│       │       └── changelog.md
│       └── code-review/
│           └── SKILL.md
├── .claude/
│   └── skills/
│       └── legacy-skill/
│           └── SKILL.md
└── ~/.config/opencode/
    └── skills/
        └── global-skill/
            └── SKILL.md
```

---

## Permission Control

Control which skills agents can access using pattern-based permissions:

```json
{
  "permission": {
    "skill": {
      "*": "allow",
      "pr-review": "allow",
      "internal-*": "deny",
      "experimental-*": "ask"
    }
  }
}
```

| Permission | Behavior |
|------------|----------|
| `allow` | Skill loads immediately |
| `deny` | Skill hidden from agent, access rejected |
| `ask` | User prompted for approval before loading |

---

## Per-Agent Override

### For custom agents (in agent frontmatter)

```markdown
---
permission:
  skill:
    "documents-*": "allow"
---
```

### For built-in agents (in `opencode.json`)

```json
{
  "agent": {
    "plan": {
      "permission": {
        "skill": {
          "internal-*": "allow"
        }
      }
    }
  }
}
```

---

## Disabling the Skill Tool

### For custom agents

```markdown
---
tools:
  skill: false
---
```

### For built-in agents

```json
{
  "agent": {
    "plan": {
      "tools": {
        "skill": false
      }
    }
  }
}
```

When disabled, the `<available_skills>` section is omitted entirely.

---

## Troubleshooting

If a skill does not show up:

1. Verify `SKILL.md` is spelled in all caps
2. Check that frontmatter includes `name` and `description`
3. Ensure skill names are unique across all locations
4. Check permissions—skills with `deny` are hidden from agents

---

## Related Files

- [Agents.md](./Agents.md) - Agent configuration
- [Rules.md](./Rules.md) - Project rules
- [Permissions.md](./Permissions.md) - Permission system

---

## Citations

- OpenCode Skills Docs: https://opencode.ai/docs/skills
