# OpenCode Server Reference

**Version:** 1.2.15  
**Last Updated:** 2026-02-28  
**Source:** https://opencode.ai/docs/server

---

## Server Architecture

OpenCode uses a client-server architecture where the TUI acts as a client that communicates with an HTTP server.

```
┌─────────────────┐      HTTP/JSON      ┌─────────────────┐
│   OpenCode TUI  │ ◄─────────────────► │  OpenCode Server│
│   (Client)      │                     │  (HTTP API)     │
└─────────────────┘                     └─────────────────┘
        │                                       │
        │                                       │
        ▼                                       ▼
┌─────────────────┐                     ┌─────────────────┐
│  User Interface │                     │  AI Providers   │
│  (Terminal)     │                     │  (LLM APIs)     │
└─────────────────┘                     └─────────────────┘
```

---

## Server Types

1. **TUI Mode**: Runs both TUI and server together (default)
2. **Serve Mode**: Standalone server without TUI (`opencode serve`)
3. **Web Mode**: Browser-based interface (`opencode web`)

---

## Server Configuration

```bash
opencode serve [--port <number>] [--hostname <string>] [--cors <origin>]
```

| Flag | Description | Default |
|------|-------------|---------|
| `--port` | Port to listen on | `4096` |
| `--hostname` | Hostname to listen on | `127.0.0.1` |
| `--mdns` | Enable mDNS discovery | `false` |
| `--mdns-domain` | Custom domain name for mDNS service | `opencode.local` |
| `--cors` | Additional browser origins to allow | `[]` |

---

## CORS Configuration

```bash
opencode serve --cors http://localhost:5173 --cors https://app.example.com
```

---

## Server Authentication

```bash
OPENCODE_SERVER_PASSWORD=your-password opencode serve

# Custom username
OPENCODE_SERVER_USERNAME=custom-user OPENCODE_SERVER_PASSWORD=your-password opencode serve
```

---

## mDNS Discovery

```bash
opencode serve --mdns --mdns-domain opencode.local
```

---

## Network Configuration

```bash
# HTTPS proxy (recommended)
export HTTPS_PROXY=https://proxy.example.com:8080

# HTTP proxy (if HTTPS not available)
export HTTP_PROXY=http://proxy.example.com:8080

# Bypass proxy for local server (required)
export NO_PROXY=localhost,127.0.0.1

# Proxy authentication
export HTTPS_PROXY=http://username:password@proxy.example.com:8080

# Custom certificates
export NODE_EXTRA_CA_CERTS=/path/to/ca-cert.pem
```

---

## Server API Endpoints

### Global Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/global/health` | Server health and version |
| `GET` | `/global/event` | Global events (SSE stream) |

### Session Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/session` | List all sessions |
| `POST` | `/session` | Create new session |
| `GET` | `/session/:id` | Get session details |
| `DELETE` | `/session/:id` | Delete session |
| `POST` | `/session/:id/message` | Send message to session |
| `POST` | `/session/:id/command` | Execute slash command |
| `POST` | `/session/:id/abort` | Abort running session |
| `GET` | `/session/:id/diff` | Get session diff |

### File Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/find?pattern=<pat>` | Search text in files |
| `GET` | `/find/file?query=<q>` | Find files by name |
| `GET` | `/find/symbol?query=<q>` | Find workspace symbols |
| `GET` | `/file?path=<path>` | List files/directories |
| `GET` | `/file/content?path=<p>` | Read file content |

---

## OpenAPI Specification

The server exposes an OpenAPI 3.1 spec at:

```
http://localhost:4096/doc
```

---

## Related Files

- [CLI.md](./CLI.md) - Command line interface
- [SDK.md](./SDK.md) - SDK for programmatic access
- [Plugins.md](./Plugins.md) - Plugin system
- [MCP.md](./MCP.md) - MCP server integration

---

## Citations

- OpenCode Server Docs: https://opencode.ai/docs/server
- OpenCode Network Docs: https://opencode.ai/docs/network
- OpenCode Enterprise: https://opencode.ai/docs/enterprise
