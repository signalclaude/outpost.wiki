# Multi-Account Profiles

Outpost supports multiple Microsoft accounts via named profiles. Each profile has its own config, token cache, and workspace directory.

## Setup

```bash
outpost --profile work setup
outpost --profile personal setup
```

## Usage

```bash
outpost --profile work cal today
outpost --profile personal mail list
outpost --profile work task add "Review PR"
```

The `--profile` flag works with every command. If omitted, the default (unnamed) profile is used.

## How It Works

Each profile stores its config and tokens in a subdirectory:
- **Windows:** `%LOCALAPPDATA%\outpost\profiles\<name>\`
- **macOS:** `~/Library/Application Support/outpost/profiles/<name>/`
- **Linux:** `~/.config/outpost/profiles/<name>/`

This means each profile can have:
- Different Microsoft accounts
- Different enabled features (e.g. Teams on work, not on personal)
- Different timezone settings
- Separate MCP API keys
