# Commands: Teams

Manage Microsoft Teams channels, chats, and files. Requires enabling Teams during `outpost setup` — see [[Permissions & Scopes]].

## Teams & Channels

```bash
outpost teams list                        # your joined teams
outpost teams channels <team-id>          # channels in a team
```

## Channel Messages

```bash
outpost teams messages <team-id> <channel-id>                # read messages
outpost teams messages <team-id> <channel-id> --top 50       # last 50 messages
outpost teams send <team-id> <channel-id> --body "Hi team!"  # send a message
```

## 1:1 and Group Chats

```bash
outpost teams chats                       # list recent chats
outpost teams chats --top 50              # last 50 chats
outpost teams chat-messages <chat-id>     # read messages from a chat
outpost teams chat-send <chat-id> --body "Hey!"  # send a chat message
```

Chat types shown: `oneOnOne`, `group`, and `meeting`.

## Files (SharePoint)

```bash
outpost teams files <team-id> <channel-id>             # list files in channel
outpost teams download <drive-id> <item-id>            # download a file
outpost teams upload <drive-id> <parent-id> report.pdf # upload a file (<4MB)
```

File IDs come from the `teams files` output. Download saves to the current directory.

## Common Options

All Teams commands support:
- `--output`, `-o` — `table` or `json`
- `--full-id` — show full IDs (on list commands)
- `--top`, `-n` — number of results (on message/chat list commands)
