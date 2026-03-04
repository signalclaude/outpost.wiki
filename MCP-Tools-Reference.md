# MCP Tools Reference

Outpost exposes 39 MCP tools for Claude Desktop and other MCP clients.

## Tools by Category

| Category | Tools |
|----------|-------|
| Tasks | `task_add`, `task_list`, `task_update`, `task_complete`, `task_delete`, `task_lists`, `task_lists_create`, `task_lists_delete` |
| Calendar | `cal_add`, `cal_today`, `cal_list`, `cal_next`, `cal_update`, `cal_delete` |
| Email | `mail_list`, `mail_read`, `mail_send`, `mail_reply`, `mail_delete`, `mail_search`, `mail_attachments`, `mail_download_attachment` |
| Contacts | `contact_list`, `contact_search` |
| Teams | `teams_list`, `teams_channels`, `teams_messages`, `teams_send`, `teams_chats`, `teams_chat_messages`, `teams_chat_send`, `teams_files`, `teams_download`, `teams_upload` |
| Workspace | `teams_workspace_list`, `teams_workspace_read`, `teams_workspace_write`, `teams_workspace_extract` |
| Auth | `auth_status` |

## Teams Tools

Teams MCP tools are **feature-gated** — they return a clear error message if Teams is not enabled in the config. Enable Teams via `outpost setup`.

## Workspace Tools

Workspace tools operate on a local transient directory and do not require Graph API permissions.

### File workflow

1. **`teams_download`** — download a file from Teams/SharePoint to the workspace
2. **`teams_workspace_extract`** — extract plain text from binary files (DOCX, XLSX, PPTX, PDF)
3. **`teams_workspace_read`** — read text files (markdown, CSV, plain text)
4. **`teams_workspace_write`** — create text files for sharing
5. **`teams_upload`** — upload text files back to Teams/SharePoint

### Binary file handling

- Binary files (DOCX, XLSX, PPTX, PDF) are **read-only** via `teams_workspace_extract`
- Text files can be read, written, and uploaded
- `teams_workspace_read` on a binary file returns metadata and a path hint instead of crashing

### Workspace location

The workspace directory is in the system temp directory:

```bash
python -c "import tempfile; print(tempfile.gettempdir() + '/outpost/workspace')"
```

The workspace is automatically cleaned each time the MCP server starts.

## Calendar Tools

Calendar MCP tools accept an optional `timezone` parameter (IANA format, e.g. `America/New_York`). If not provided, the timezone from config is used.

The `cal_add` and `cal_update` tools accept a `show_as` parameter: `free`, `tentative`, `busy`, `oof`, or `workingElsewhere`.

## Output Format

All MCP tools return structured data (dicts or lists) that Claude can interpret directly. There is no table/JSON toggle — MCP tools always return structured data.
