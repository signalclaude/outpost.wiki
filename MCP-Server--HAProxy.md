# MCP Server: HAProxy

Reverse proxy configuration for HAProxy with TLS termination.

## Prerequisites

- HAProxy 2.0+ installed
- A TLS certificate (PEM format — cert + key concatenated)
- Outpost MCP server running: `outpost mcp serve --transport sse --host 0.0.0.0 --port 8080`

## Configuration

```haproxy
global
    log stdout format raw local0
    maxconn 256

defaults
    mode http
    timeout connect 5s
    timeout client  86400s   # SSE connections are long-lived
    timeout server  86400s
    timeout tunnel  86400s

frontend https_in
    bind *:443 ssl crt /etc/haproxy/certs/outpost.pem
    default_backend outpost_mcp

backend outpost_mcp
    server mcp1 127.0.0.1:8080
    # Disable buffering for SSE
    option http-no-delay
    http-request disable-l7-retry
```

### Key settings for SSE

- `timeout client/server 86400s` — SSE connections are long-lived; default timeouts will kill them
- `timeout tunnel 86400s` — for upgraded connections
- `option http-no-delay` — forward SSE events immediately

## PEM Certificate

HAProxy expects a single PEM file with the certificate and private key concatenated:

```bash
cat outpost.crt outpost.key > /etc/haproxy/certs/outpost.pem
```

For a self-signed certificate:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout outpost.key -out outpost.crt \
  -subj "/CN=outpost.local"
cat outpost.crt outpost.key > /etc/haproxy/certs/outpost.pem
```

## Test

```bash
curl -k -H "Authorization: Bearer YOUR_API_KEY" https://outpost.local/sse
```

## See Also

- [[MCP Server: Remote Access|MCP-Server--Remote-Access]] — overview and architecture
- [[Claude Connector|MCP-Server--Claude-Connector]] — register the HTTPS URL with Claude
