# OpenCode Agents System

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/agents

---

## Core Concept

Agents are specialized AI assistants that can be configured for specific tasks and workflows. They allow you to create focused tools with custom prompts, models, and tool access.

---

## Agent Types

### Primary Agents

Primary agents are the main assistants you interact with directly. You can cycle through them using the **Tab** key, or your configured `switch_agent` keybind. These agents handle your main conversation. Tool access is configured via permissions.

**Built-in Primary Agents:**
- **Build** - Default agent with all tools enabled
- **Plan** - Restricted agent, all `edit` and `bash` set to `"ask"` by default

### Subagents

Subagents are specialized assistants that primary agents can invoke for specific tasks. You can also manually invoke them by **@ mentioning** them in your messages.

**Built-in Subagents:**
- **General** - General-purpose agent with full tool access (except todo)
- **Explore** - Fast, read-only agent for exploring codebases

---

## Built-in Agents

| Agent | Mode | Purpose |
|-------|------|---------|
| Build | primary | Default agent with all tools enabled |
| Plan | primary | Read-only analysis with restricted permissions |
| General | subagent | Multi-step tasks with full tool access |
| Explore | subagent | Fast, read-only codebase exploration |
| Compaction | primary (hidden) | Compacts long context into summaries |
| Title | primary (hidden) | Generates session titles |
| Summary | primary (hidden) | Creates session summaries |

---

## Usage Patterns

1. For primary agents, use the **Tab** key to cycle through them during a session.

2. Subagents can be invoked:
   - **Automatically** by primary agents for specialized tasks based on their descriptions
   - Manually by **@ mentioning** a subagent in your message:
     ```
     @general help me search for this function
     ```

3. **Navigation between sessions**: When subagents create their own child sessions, you can navigate using:
   - **<Leader>+Right** to cycle forward through parent → child1 → child2 → … → parent
   - **<Leader>+Left** to cycle backward

---

## Agent File Format (JSON)

Configure agents in your `opencode.json` config file:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agent": {
    "build": {
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "{file:./prompts/build.txt}",
      "tools": {
        "write": true,
        "edit": true,
        "bash": true
      }
    },
    "plan": {
      "mode": "primary",
      "model": "anthropic/claude-haiku-4-20250514",
      "tools": {
        "write": false,
        "edit": false,
        "bash": false
      }
    },
    "code-reviewer": {
      "description": "Reviews code for best practices and potential issues",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-20250514",
      "prompt": "You are a code reviewer. Focus on security, performance, and maintainability.",
      "tools": {
        "write": false,
        "edit": false
      }
    }
  }
}
```

---

## Agent File Format (Markdown)

Place them in:
- Global: `~/.config/opencode/agents/`
- Per-project: `.opencode/agents/`

```markdown
---
description: Reviews code for quality and best practices
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.1
tools:
  write: false
  edit: false
  bash: false
---

You are in code review mode. Focus on:
- Code quality and best practices
- Potential bugs and edge cases
- Performance implications
- Security considerations

Provide constructive feedback without making direct changes.
```

The markdown file name becomes the agent name. For example, `review.md` creates a `review` agent.

---

## Agent Options Reference

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `description` | string | Yes | Brief description of what the agent does |
| `mode` | string | No | `primary`, `subagent`, or `all` (default: `all`) |
| `model` | string | No | Override model for this agent |
| `prompt` | string | No | Custom system prompt file path |
| `tools` | object | No | Enable/disable specific tools |
| `permission` | object | No | Override permissions for this agent |
| `temperature` | number | No | Control randomness (0.0-1.0) |
| `steps` | number | No | Max agentic iterations before text-only |
| `hidden` | boolean | No | Hide from @ autocomplete (subagents only) |
| `color` | string | No | UI color (hex or theme color) |
| `top_p` | number | No | Alternative to temperature |
| `disable` | boolean | No | Disable the agent |

---

## Temperature Ranges

| Range | Use Case |
|-------|----------|
| 0.0-0.2 | Very focused and deterministic responses, ideal for code analysis and planning |
| 0.3-0.5 | Balanced responses with some creativity, good for general development tasks |
| 0.6-1.0 | More creative and varied responses, useful for brainstorming and exploration |

---

## Creating Agents via CLI

```bash
opencode agent create
```

This interactive command will:

1. Ask where to save the agent; global or project-specific.
2. Description of what the agent should do.
3. Generate an appropriate system prompt and identifier.
4. Let you select which tools the agent can access.
5. Finally, create a markdown file with the agent configuration.

---

## Task Permissions

Control which subagents an agent can invoke via the Task tool:

```json
{
  "agent": {
    "orchestrator": {
      "mode": "primary",
      "permission": {
        "task": {
          "*": "deny",
          "orchestrator-*": "allow",
          "code-reviewer": "ask"
        }
      }
    }
  }
}
```

When set to `deny`, the subagent is removed from the Task tool description entirely.

---

## Agent Examples

### Documentation Agent

```markdown
---
description: Writes and maintains project documentation
mode: subagent
tools:
  bash: false
---

You are a technical writer. Create clear, comprehensive documentation.

Focus on:
- Clear explanations
- Proper structure
- Code examples
- User-friendly language
```

### Security Auditor

```markdown
---
description: Performs security audits and identifies vulnerabilities
mode: subagent
tools:
  write: false
  edit: false
---

You are a security expert. Focus on identifying potential security issues.

Look for:
- Input validation vulnerabilities
- Authentication and authorization flaws
- Data exposure risks
- Dependency vulnerabilities
- Configuration security issues
```

### Deep Thinker (OpenAI Reasoning)

```json
{
  "agent": {
    "deep-thinker": {
      "description": "Agent that uses high reasoning effort for complex problems",
      "model": "openai/gpt-5",
      "reasoningEffort": "high",
      "textVerbosity": "low"
    }
  }
}
```

---

## Related Files

- [Skills.md](./Skills.md) - Reusable skill definitions
- [Permissions.md](./Permissions.md) - Permission system
- [Tools.md](./Tools.md) - Tool configuration

---

## Citations

- OpenCode Agents Docs: https://opencode.ai/docs/agents
