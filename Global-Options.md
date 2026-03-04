# Global Options

These options work with any outpost command.

## `--version` / `-V`

Show the installed version and exit.

```bash
outpost --version
# outpost 0.1.2
```

## `--output` / `-o`

Choose output format. Available on every data command.

```bash
outpost task list --output json
outpost cal today --output table          # default
```

- `table` — human-readable Rich table (default)
- `json` — machine-readable JSON, suitable for scripting and AI agents

## `--profile`

Use a named profile for multi-account support.

```bash
outpost --profile work cal today
outpost --profile personal mail list
```

See [[Multi-Account Profiles]] for details.

## `--full-id`

Show full Microsoft Graph IDs on list commands. By default, IDs are truncated to 8 characters.

```bash
outpost task list --full-id
outpost cal today --full-id
```

## `outpost update`

Check for new releases and self-update.

```bash
outpost update              # check and install latest
outpost update --check      # just check, don't install
outpost update --force      # bypass 24h cache
```

See [[Updating]] for details.
