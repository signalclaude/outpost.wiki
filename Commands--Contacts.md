# Commands: Contacts

Search Outlook contacts (read-only).

## List Contacts

```bash
outpost contact list
outpost contact list --top 100
outpost contact list --output json
```

Options:
- `--top`, `-n` — number of contacts (default: 50)
- `--output`, `-o` — `table` or `json`

## Search Contacts

```bash
outpost contact search "alice"
outpost contact search "alice@work.com"
```

Searches by display name or email address.

Options:
- `--top`, `-n` — number of results (default: 25)
- `--output`, `-o` — `table` or `json`
