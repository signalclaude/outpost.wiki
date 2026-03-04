# MCP Server: Remote Access

Access the Outpost MCP server from Claude iOS, Claude web, or any remote MCP client over your network.

## Architecture

```
Claude iOS/Web  ──HTTPS──>  Reverse Proxy  ──HTTP──>  outpost mcp serve
                            (TLS termination)         (SSE or streamable-http)
```

Outpost serves HTTP on your LAN. A reverse proxy (nginx, HAProxy, or Caddy) handles TLS termination and forwards traffic. You register the HTTPS URL as a Claude connector.

## Quick Start

### 1. Generate an API key

```bash
outpost mcp key
```

This auto-generates a secure bearer token and displays it. Save it — you'll need it for your Claude connector config.

To rotate the key later:
```bash
outpost mcp key --regenerate
```

### 2. Start the server

```bash
# SSE transport (legacy, widely supported)
outpost mcp serve --transport sse --host 0.0.0.0 --port 8080

# Streamable HTTP transport (newer MCP spec)
outpost mcp serve --transport streamable-http --host 0.0.0.0 --port 8080
```

- `--host 0.0.0.0` binds to all interfaces (required for LAN access)
- `--port 8080` — choose any available port
- `--transport sse` — SSE transport (compatible with most MCP clients)
- `--transport streamable-http` — newer MCP transport (check client support)

### 3. Set up a reverse proxy

You need TLS termination for Claude connectors. Choose one:

- [[nginx|MCP-Server--nginx]] — most common, widely documented
- [[HAProxy|MCP-Server--HAProxy]] — high-performance, enterprise-grade
- [[Caddy|MCP-Server--Caddy]] — auto-provisions TLS certificates, zero config

### 4. Register as a Claude connector

See [[Claude Connector|MCP-Server--Claude-Connector]] for step-by-step instructions.

## Authentication

All network transport requests require a bearer token. The API key is auto-generated on first use and stored in your config file (`mcp_api_key` field).

Requests without a valid `Authorization: Bearer <key>` header receive a `401 Unauthorized` response.

The key is per-profile — each [[profile|Multi-Account-Profiles]] has its own API key.

## SSE vs Streamable HTTP

| | SSE | Streamable HTTP |
|---|---|---|
| Protocol | HTTP GET + text/event-stream | HTTP POST + JSON response streaming |
| MCP spec | Legacy | Current |
| Client support | Broad | Growing |
| Default path | `/sse` | `/mcp` |

When in doubt, use SSE — it's supported by all current MCP clients. Streamable HTTP is the future direction but client adoption is still catching up.

## Security Considerations

- **Always use TLS** — the bearer token is sent in HTTP headers. Without TLS, it's visible on the network.
- **Firewall** — only expose the reverse proxy port, not the outpost port directly.
- **Key rotation** — use `outpost mcp key --regenerate` periodically or if a key is compromised.
- **Local only by default** — stdio transport (the default) has no network exposure. Network access is opt-in.
