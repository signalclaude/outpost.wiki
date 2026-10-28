> [!IMPORTANT]
> ## This documents an archived project.
>
> `outpost` is a single-user CLI with a local stdio MCP server. It is no longer
> maintained, and this wiki is kept only as a record of its final state.
>
> Its successor is **[OutPost2](https://github.com/BrewingCoder/outpost2)** — a
> self-hosted, multi-user server with *named* connections, built for the case this CLI
> could not serve: reaching several unrelated Microsoft tenants conversationally from a
> phone. It is a rewrite and shares no code, so nothing on this wiki applies to it.

# Outpost

Your outpost to Outlook — from the terminal.

A fast CLI for Microsoft **Tasks**, **Calendar**, **Email**, **Contacts**, and **Teams** via the Microsoft Graph API. Human-friendly with natural-language dates, AI-agent-ready with JSON output and a 39-tool MCP server for Claude Desktop.

## Documentation

### Getting Started
- [[Installation]]
- [[Setup & Authentication|Setup-&-Authentication]]
- [[Multi-Account Profiles|Multi-Account-Profiles]]
- [[Updating]]

### Commands
- [[Tasks|Commands--Tasks]]
- [[Calendar|Commands--Calendar]]
- [[Email|Commands--Email]]
- [[Contacts|Commands--Contacts]]
- [[Teams|Commands--Teams]]
- [[Global Options|Global-Options]]

### MCP Server
- [[Local Setup|MCP-Server--Local-Setup]] — Claude Desktop via stdio
- [[Remote Access|MCP-Server--Remote-Access]] — SSE/streamable-http over the network
  - [[nginx|MCP-Server--nginx]]
  - [[HAProxy|MCP-Server--HAProxy]]
  - [[Caddy|MCP-Server--Caddy]]
  - [[Claude Connector|MCP-Server--Claude-Connector]]
- [[MCP Tools Reference|MCP-Tools-Reference]]

### Reference
- [[Permissions & Scopes|Permissions-&-Scopes]]
- [[Known Limitations|Known-Limitations]]
