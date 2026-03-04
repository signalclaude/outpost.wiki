# MCP Server: Claude Connector

Register your Outpost MCP server as a Claude connector so Claude iOS, web, and other clients can access it.

## Prerequisites

- Outpost MCP server running with network transport (see [[MCP Server: Remote Access|MCP-Server--Remote-Access]])
- A reverse proxy with TLS configured (see [[nginx|MCP-Server--nginx]], [[HAProxy|MCP-Server--HAProxy]], or [[Caddy|MCP-Server--Caddy]])
- Your API key: `outpost mcp key`

## Register the Connector

1. Go to [claude.ai](https://claude.ai) and sign in
2. Navigate to **Settings** > **Connectors**
3. Click **Add Connector**
4. Fill in:
   - **Name:** Outpost (or any name you prefer)
   - **URL:** your HTTPS URL (e.g. `https://outpost.yourdomain.com/sse`)
   - **Authentication:** Bearer token
   - **Token:** paste the API key from `outpost mcp key`
5. Save

## Using from Claude

Once registered, Claude will have access to all Outpost MCP tools. You can:
- Manage tasks, calendar, email from Claude iOS while away from your desk
- Ask Claude to draft and send emails
- Check your schedule or upcoming meetings
- Read and respond to Teams messages

## Troubleshooting

### "Connection refused"
- Verify outpost is running: `outpost mcp serve --transport sse --host 0.0.0.0 --port 8080`
- Verify the reverse proxy is running and forwarding to the correct port
- Check firewall rules — the reverse proxy port must be accessible

### "401 Unauthorized"
- Verify the API key matches: `outpost mcp key`
- If you regenerated the key, update it in the Claude connector settings

### "Connection timeout"
- SSE connections are long-lived — ensure your reverse proxy timeouts are set high (see proxy-specific pages)
- Check that `proxy_buffering off` (nginx) or `flush_interval -1` (Caddy) is set

### Tools not appearing
- Verify the URL path is correct (`/sse` for SSE transport, `/mcp` for streamable-http)
- Test with curl: `curl -H "Authorization: Bearer YOUR_KEY" https://your-url/sse`
