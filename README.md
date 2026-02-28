# OpenCode Architect & Engineer

Expert guidance for OpenCode configuration, architecture, and best practices.

## What This Covers

The OpenCode Architect Engineer provides authoritative guidance on:
- OpenCode configuration (opencode.json, AGENTS.md, skills)
- Security hardening and permissions
- Multi-agent workflow design
- MCP server integration
- IDE integration (Zed, JetBrains, Neovim via ACP)
- Performance optimization
- Troubleshooting

## When to Invoke

Use this agent when you need:
- Configuration review or recommendations
- Architecture advice for OpenCode integrations
- Security hardening guidance
- Performance optimization
- Troubleshooting assistance
- Best practices for skills/agents/rules

## Key Capabilities

### Configuration Review
- OpenCode structure analysis
- Security configuration validation
- Permissions recommendation
- Performance optimization

### Architecture Design
- Multi-agent workflows
- MCP server configurations
- IDE integration strategies
- CI/CD integration

### Best Practices
- Security hardening (deny-by-default permissions)
- Cost optimization (model selection, caching)
- Performance tuning (context management, LSP)
- Team collaboration patterns

## Quick Recommendations

### Security (Critical)
```json
{
  "permission": {
    "deny": ["*"],
    "allow": ["read(*)", "glob(*)", "grep(*)"],
    "ask": ["edit(*)", "write(*)", "bash(*)"]
  }
}
```

### Cost Optimization
- Use `small_model` for titles and simple tasks
- Enable prompt caching for static content
- Use free models for non-critical work

### Performance
- Disable MCP servers globally, enable per-agent
- Use agent-specific models
- Limit AGENTS.md to 100-300 lines

## Installation

OpenCode ships with this agent pre-configured. To customize:

1. Edit `~/.config/opencode/agents/opencode-architect-engineer.md`
2. Modify skill recommendations in the `skills:` section
3. Adjust `tools:` permissions based on your security model

## License

MIT License - see LICENSE file for details.

## Related Projects

- [opencode-knowledge](https://github.com/opencode/opencode-knowledge) - OpenCode documentation and knowledge base
