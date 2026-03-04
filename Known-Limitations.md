# Known Limitations

## Binary file performance via MCP Filesystem Server
Reading and writing binary files (DOCX, PDF, XLSX) through the MCP Filesystem Server is slow. The server must parse the file through a Python subprocess, which adds significant latency for larger documents. Plain text files via `teams_workspace_read` are fast.

## Upload size limit
`teams_upload` uses simple PUT upload, limited to files under 4 MB. Larger files require the Graph API upload session workflow, which is not yet implemented.

## Contacts are read-only
`contact_list` and `contact_search` support reading only. Write/update/delete operations are not yet available.

## No multi-user OAuth
Each profile uses a single device code flow. Delegated multi-user auth (e.g. shared app with per-user tokens) is not yet supported.

## Calendar timezone
Requires manual configuration via `outpost setup`. There is no auto-detection of the user's local timezone.

## SSE transport deprecation
The MCP spec is moving from SSE to streamable HTTP. Outpost supports both (`--transport sse` and `--transport streamable-http`), but client support for streamable HTTP is still catching up. SSE remains the safe default for now.
