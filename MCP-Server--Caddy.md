# MCP Server: Caddy

Reverse proxy configuration for Caddy. Caddy automatically provisions and renews TLS certificates — zero certificate management.

## Prerequisites

- [Caddy](https://caddyserver.com/) installed
- Outpost MCP server running: `outpost mcp serve --transport sse --host 0.0.0.0 --port 8080`

## Configuration

### With a public domain (auto TLS via Let's Encrypt)

```
outpost.yourdomain.com {
    reverse_proxy 127.0.0.1:8080 {
        flush_interval -1
    }
}
```

That's it. Caddy automatically obtains a TLS certificate from Let's Encrypt when the domain points to your server.

### With a LAN hostname (self-signed)

```
outpost.local {
    tls internal
    reverse_proxy 127.0.0.1:8080 {
        flush_interval -1
    }
}
```

`tls internal` generates a self-signed certificate from Caddy's local CA.

## Key Settings

- `flush_interval -1` — flush response immediately (required for SSE event streaming). Without this, Caddy buffers the response and SSE events are delayed.

## Run

```bash
caddy run --config Caddyfile
```

## Test

```bash
curl -k -H "Authorization: Bearer YOUR_API_KEY" https://outpost.local/sse
```

## Why Caddy?

Caddy is the simplest option for TLS:
- **Public domain:** automatic Let's Encrypt certificates, zero config
- **LAN:** `tls internal` generates a self-signed cert with one line
- **No certificate renewal scripts** — Caddy handles it automatically

The trade-off: Caddy is less common in enterprise environments than nginx or HAProxy.

## See Also

- [[MCP Server: Remote Access|MCP-Server--Remote-Access]] — overview and architecture
- [[Claude Connector|MCP-Server--Claude-Connector]] — register the HTTPS URL with Claude
