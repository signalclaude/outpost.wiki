# Commands: Calendar

Manage Outlook calendar events.

## Add an Event

```bash
outpost cal add "Standup" --start "tomorrow 9am" --duration 15
outpost cal add "Review" --start "friday 2pm" --end "friday 3pm" --attendee alice@work.com
outpost cal add "Focus time" --start "monday 2pm" --duration 120 --show-as busy
```

Options:
- `--start`, `-s` — start time (required, natural language)
- `--end`, `-e` — end time (natural language)
- `--duration`, `-d` — duration in minutes (alternative to `--end`)
- `--attendee`, `-a` — attendee email (repeatable for multiple attendees)
- `--show-as` — `free`, `tentative`, `busy`, `oof`, or `workingElsewhere`
- `--timezone`, `--tz` — IANA timezone override (e.g. `America/New_York`)
- `--output`, `-o` — `table` or `json`

## View Events

```bash
outpost cal today                         # today's events
outpost cal next                          # next upcoming event
outpost cal next --count 5                # next 5 events
outpost cal list --week                   # this week
outpost cal list --date "next monday"     # specific day
```

## Update an Event

```bash
outpost cal update <id> --title "New title"
outpost cal update <id> --start "tomorrow 10am" --attendee bob@work.com
outpost cal update <id> --show-as free --timezone Europe/London
```

Options: same as `cal add` (all optional).

## Delete an Event

```bash
outpost cal delete <id>
```

## Timezone

Calendar commands use the timezone from your config (set during `outpost setup`). Override per-command with `--timezone` / `--tz`:

```bash
outpost cal add "Call" --start "3pm" --timezone America/Los_Angeles
```
