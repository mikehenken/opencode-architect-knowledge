# OpenCode Models Reference

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/models

---

## Model ID Format

**Format:** `provider_id/model_id`

**Examples:**
- `anthropic/claude-sonnet-4-5`
- `openai/gpt-5`
- `opencode/gpt-5.1-codex`

---

## Model Configuration

### Basic Configuration

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-4-5",
  "small_model": "anthropic/claude-haiku-4-5"
}
```

### Fast/Smart Model Split

Use `model` for primary tasks and `small_model` for lightweight operations like title generation and summaries.

---

## Model-Specific Options

### Anthropic

```json
{
  "provider": {
    "anthropic": {
      "models": {
        "claude-sonnet-4-5-20250929": {
          "options": {
            "thinking": {
              "type": "enabled",
              "budgetTokens": 16000
            }
          }
        }
      }
    }
  }
}
```

**Variants:** `high`, `max` (thinking budget)

### OpenAI

```json
{
  "provider": {
    "openai": {
      "models": {
        "gpt-5": {
          "options": {
            "reasoningEffort": "high",
            "textVerbosity": "low"
          }
        }
      }
    }
  }
}
```

**Variants:** `none`, `minimal`, `low`, `medium`, `high`, `xhigh` (reasoning effort)

### Google

**Variants:** `low`, `high` (effort/token budget)

---

## Prompt Caching (Anthropic)

Enable prompt caching to reduce costs:

```json
{
  "provider": {
    "anthropic": {
      "options": {
        "setCacheKey": true
      }
    }
  }
}
```

---

## Multi-Provider Strategy

```json
{
  "provider": {
    "anthropic": {
      "options": { "setCacheKey": true }
    },
    "openai": {},
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": {
        "llama3.2": { "name": "Llama 3.2" }
      }
    }
  }
}
```

---

## Local Model Configuration

### Ollama

```json
{
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "llama3.2": { "name": "Llama 3.2" },
        "codellama": { "name": "Code Llama" }
      }
    }
  },
  "model": "ollama/llama3.2"
}
```

**Tip:** If tool calls fail, increase `num_ctx` in Ollama (16k-32k).

### LM Studio

Same OpenAI-compatible pattern:

```json
{
  "provider": {
    "lmstudio": {
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "http://localhost:1234/v1"
      }
    }
  }
}
```

---

## Context Windows

| Model | Context Window |
|-------|----------------|
| Claude | 200K tokens |
| GPT | 128K tokens |
| Gemini | 2M tokens |

Automatic compaction manages context usage.

---

## Models CLI

```bash
# List all providers
opencode models

# Filter by provider
opencode models anthropic

# Refresh cache
opencode models --refresh

# Show costs
opencode models --verbose
```

---

## Models.dev Integration

OpenCode uses Models.dev for model discovery and configuration.

**Custom URL:**

```bash
OPENCODE_MODELS_URL=https://custom.url/models.json opencode
```

**Disable remote fetch:**

```bash
OPENCODE_DISABLE_MODELS_FETCH=true opencode
```

---

## Experimental Models

```bash
OPENCODE_ENABLE_EXPERIMENTAL_MODELS=true opencode
```

---

## Troubleshooting

### Local Model Issues

**Common Issues:**
- Tool calling struggles with local models
- Context window problems despite configuration
- Performance degradation (5+ minute response times)

**Mitigation:**
- Increase `num_ctx` in Ollama
- Use models specifically trained for tool calling
- Consider cloud models for complex tasks

---

## Related Files

- [Ecosystem.md](./Ecosystem.md) - Provider list
- [Permissions.md](./Permissions.md) - Permission system

---

## Citations

- OpenCode Models Docs: https://opencode.ai/docs/models
- OpenCode Providers Docs: https://opencode.ai/docs/providers
- Models.dev: https://models.dev
- Vercel AI SDK: https://ai-sdk.dev
