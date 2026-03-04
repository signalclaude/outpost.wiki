# Updating

## Auto-check

When you run any command in an interactive terminal, outpost checks for updates once every 24 hours (cached). If a newer version exists, you'll see:

```
Update available: 0.1.2 → 0.2.0. Run 'outpost update' to upgrade.
```

This check is silent in non-interactive contexts (MCP server, pipes, scripts).

## Update Command

```bash
outpost update              # check and install the latest release
outpost update --check      # just check, don't install
outpost update --force      # bypass cache, check GitHub now
```

The update command downloads the latest wheel from GitHub Releases and installs it via pip. If no wheel is available, it falls back to `pip install git+https://...`.

## Manual Update

```bash
pip install --upgrade git+https://github.com/signalclaude/outpost.git
```

Or install a specific version:
```bash
pip install --upgrade git+https://github.com/signalclaude/outpost.git@v0.2.0
```

## Version Check

```bash
outpost --version
```
