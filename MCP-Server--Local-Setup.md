# MCP Server: Local Setup

Outpost includes a built-in MCP server with 39 tools, enabling Claude Desktop to manage your Outlook directly.

## Claude Desktop Configuration

Add to your Claude Desktop config file (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "outpost": {
      "command": "outpost-mcp",
      "args": []
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "<workspace-path>"
      ]
    }
  }
}
```

### Config file location

- **Windows (MSIX):** `%LOCALAPPDATA%\Packages\Claude_<hash>\LocalCache\Roaming\Claude\claude_desktop_config.json`
- **Windows (standalone):** `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`

### Workspace path

The `filesystem` server is optional but recommended — it gives Claude Desktop direct access to downloaded files. Replace `<workspace-path>` with your actual path:

```bash
python -c "import tempfile; print(tempfile.gettempdir() + '/outpost/workspace')"
```

Use double backslashes in the JSON config on Windows (e.g. `C:\\Temp\\outpost\\workspace`).

> **Note:** Run `outpost setup` first to create the workspace directory, or the filesystem server will fail to start.

## Running Manually

```bash
outpost mcp serve                         # stdio (default)
```

## MCP Workspace Workflow

Teams file operations use a transient workspace directory so Claude Desktop can download, read, and share files:

1. `teams_download` — download a file from Teams to the workspace
2. `teams_workspace_extract` — extract text from binary files (DOCX, XLSX, PPTX, PDF)
3. `teams_workspace_read` — read text files (markdown, CSV, plain text)
4. `teams_workspace_write` — create text files for sharing
5. `teams_upload` — upload text files back to Teams/SharePoint

Binary files (DOCX, XLSX, PPTX, PDF) are read-only — extract and analyze their content, but don't modify and re-upload them (formatting would be lost).

The workspace is automatically cleaned each time the MCP server starts.

## See Also

- [[MCP Tools Reference]] — complete list of all 39 tools
- [[MCP Server: Remote Access|MCP-Server--Remote-Access]] — access from mobile/LAN via SSE
