# MCP Server: nginx

Reverse proxy configuration for nginx with TLS termination.

## Prerequisites

- nginx installed
- A TLS certificate (self-signed for LAN, or Let's Encrypt for public access)
- Outpost MCP server running: `outpost mcp serve --transport sse --host 0.0.0.0 --port 8080`

## Configuration

```nginx
server {
    listen 443 ssl;
    server_name outpost.local;  # or your domain

    ssl_certificate     /etc/nginx/ssl/outpost.crt;
    ssl_certificate_key /etc/nginx/ssl/outpost.key;

    # SSE requires these settings
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 86400s;  # keep SSE connections open (24h)
    proxy_send_timeout 86400s;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection '';  # required for SSE
    }
}
```

### Key settings for SSE

- `proxy_buffering off` — SSE events must be forwarded immediately, not buffered
- `proxy_cache off` — don't cache event streams
- `proxy_read_timeout 86400s` — SSE connections are long-lived; default 60s will kill them
- `Connection ''` — prevent nginx from adding `Connection: close`

## Self-Signed Certificate (LAN)

For local network use:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/outpost.key \
  -out /etc/nginx/ssl/outpost.crt \
  -subj "/CN=outpost.local"
```

## Test

```bash
curl -k -H "Authorization: Bearer YOUR_API_KEY" https://outpost.local/sse
```

You should see an SSE event stream. If you get `401`, check the API key (`outpost mcp key`).

## See Also

- [[MCP Server: Remote Access|MCP-Server--Remote-Access]] — overview and architecture
- [[Claude Connector|MCP-Server--Claude-Connector]] — register the HTTPS URL with Claude
