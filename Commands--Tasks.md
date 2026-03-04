# Commands: Tasks

Manage Microsoft To Do tasks.

## Add a Task

```bash
outpost task add "Review PR" --due tomorrow --priority high
outpost task add "Buy groceries" --due "next friday" --list "Shopping"
```

Options:
- `--due`, `-d` — due date (natural language: `tomorrow`, `next friday`, `2026-03-15`)
- `--list`, `-l` — task list name (default: "Tasks")
- `--priority`, `-p` — `low`, `normal` (default), or `high`
- `--output`, `-o` — `table` (default) or `json`

## List Tasks

```bash
outpost task list                         # all tasks
outpost task list --due today             # tasks due today
outpost task list --list "Work"           # tasks in a specific list
outpost task list --output json           # JSON output
```

Options:
- `--due`, `-d` — filter by due date
- `--list`, `-l` — filter by task list name
- `--full-id` — show full IDs instead of truncated
- `--output`, `-o` — `table` or `json`

## Update a Task

```bash
outpost task update <id> --title "New title"
outpost task update <id> --due "next week" --priority high
```

Options:
- `--title`, `-t` — new title
- `--due`, `-d` — new due date
- `--priority`, `-p` — new priority
- `--list`, `-l` — task list name

## Complete a Task

```bash
outpost task complete <id>
outpost task complete <id> --list "Work"
```

## Delete a Task

```bash
outpost task delete <id>
```

## Task Lists

```bash
outpost task lists                        # list all task lists
outpost task lists-create "Shopping"      # create a new list
outpost task lists-delete <list-id>       # delete a list
```
