# Installation

## Prerequisites
- Python 3.10+
- A Microsoft 365 account (personal or work/school)

## Install from GitHub

```bash
pip install git+https://github.com/signalclaude/outpost.git
```

To install a specific release:
```bash
pip install git+https://github.com/signalclaude/outpost.git@v0.1.2
```

## Install from wheel

Download a `.whl` file from [Releases](https://github.com/signalclaude/outpost/releases), then:

```bash
pip install outpost_cli-0.1.2-py3-none-any.whl
```

## Install from source (development)

```bash
git clone https://github.com/signalclaude/outpost.git
cd outpost
pip install -e ".[dev]"
```

This installs dev dependencies (pytest, respx, ruff) and links the package to your local source so edits take effect immediately.

## Verify

```bash
outpost --version
```

## Next steps

Run [[Setup & Authentication]] to connect your Microsoft account.
