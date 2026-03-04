# Commands: Email

Manage Outlook email.

## List Messages

```bash
outpost mail list                         # recent inbox
outpost mail list --unread                # unread only
outpost mail list --folder sentitems      # sent items
outpost mail list --folder drafts         # drafts
outpost mail list --top 50               # show 50 messages
```

Options:
- `--folder`, `-f` — `inbox` (default), `sentitems`, `drafts`, `deleteditems`
- `--top`, `-n` — number of messages (default: 25)
- `--unread`, `-u` — show only unread messages
- `--full-id` — show full IDs
- `--output`, `-o` — `table` or `json`

## Read a Message

```bash
outpost mail read <id>
outpost mail read <id> --download         # download attachments to current directory
```

## Send Email

```bash
outpost mail send --to "bob@work.com" --subject "Update" --body "All good!"
outpost mail send --to "bob@work.com,alice@work.com" --cc "manager@work.com" --subject "Report" --body "See attached" --attach report.pdf
```

Options:
- `--to` — recipient email (comma-separated for multiple)
- `--subject`, `-s` — email subject
- `--body`, `-b` — email body text
- `--cc` — CC recipients (comma-separated)
- `--attach`, `-a` — file to attach (repeatable)

## Reply

```bash
outpost mail reply <id> --body "Thanks!"
```

## Search

```bash
outpost mail search "quarterly report"
outpost mail search "from:alice" --top 10
```

## Delete

```bash
outpost mail delete <id>
```
