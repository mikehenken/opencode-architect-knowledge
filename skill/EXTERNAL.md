# OpenCode External Discussions

## Community Metrics

| Platform | Activity |
|----------|----------|
| GitHub Stars | 113,184 |
| GitHub Forks | 11,363 |
| GitHub Contributors | 780+ |
| GitHub Issues (Open) | 6,000+ |
| Discord | Active community |
| Reddit | r/LocalLLaMA, r/ClaudeCode |

## Key GitHub Issues

### Security Issues

| Issue | Severity | Status | Discussion |
|-------|----------|--------|------------|
| #15507 - Plaintext API key storage | Medium | Documented | Use environment variables |
| #15124 - MCP server command execution | High | Mitigated | Vet MCP servers |
| #15163 - Permission default to allow | Medium | Documented | Use deny-by-default |

### Performance Issues

| Issue | Severity | Status | Fix |
|-------|----------|--------|-----|
| #15037 - JDTLS memory leak | High | Fixed | Session.remove() |
| #14981 - structuredClone CPU regression | Medium | Fixed | Optimization |
| #15348 - Unbounded heap growth | High | Fixed | Memory management |

### Feature Requests

| Issue | Status | Description |
|-------|--------|-------------|
| #15432 - Session-level rules | Open | Rules that survive compaction |
| #15236 - E2EE remote control | Open | Enterprise remote access |
| #13957 - Plugin mesh architecture | Open | Multi-plugin coordination |

## Community Sentiment

### Common Praise

1. **Provider Flexibility**: 75+ providers, local model support
2. **Open Source**: Transparent, community-driven
3. **Performance**: Native Go TUI, fast response
4. **Feature Parity**: Comparable to Claude Code

### Common Criticism

1. **Local Model Issues**: Ollama integration problems
2. **Documentation Gaps**: Some areas underdocumented
3. **Configuration Complexity**: Learning curve
4. **Desktop App Beta**: UI bugs reported

## Major Adopters

- **kimaki** - AI coding assistant
- **opencode.nvim** - Neovim integration
- **portal** - Web interface
- **CodeNomad** - AI code migration
- **Avante.nvim** - Neovim AI plugin (113K stars)

## Related Projects

| Project | Stars | Description |
|---------|-------|-------------|
| awesome-opencode | 2,900 | Community resource list |
| opencode.cafe | - | Community hub |

---

*Last updated: 2026-03-01*
*Sources: GitHub Issues, Reddit, Discord*
