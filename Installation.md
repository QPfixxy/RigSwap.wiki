# Installation

> **Pre-release.** There are no installers yet (they're [next on the roadmap](https://github.com/QPfixxy/RigSwap/blob/main/ROADMAP.md)), so RigSwap runs from source. It takes a few minutes.

## What you need

- **Windows 11** (x64 or ARM64; Windows 10 should work but hasn't been tested) or **Linux**. macOS runs RigSwap but is only used for development.
- **Python 3.11 or newer.**
  - Windows: install it from [python.org](https://www.python.org/downloads/) or with `winget install Python.Python.3.13`.
  - Linux: usually already installed. On Ubuntu and Debian you may also need `sudo apt install python3-venv`.
- **Git**, to download the code (or download the ZIP from the GitHub page instead).

No administrator rights are needed, now or when RigSwap runs.

## Install

```bash
git clone https://github.com/QPfixxy/RigSwap.git
cd RigSwap
python3 -m venv .venv
```

Activate the environment:

```bash
# Linux
source .venv/bin/activate
```

```powershell
# Windows (PowerShell)
.venv\Scripts\activate
```

Then install and start it:

```bash
pip install -e .
rigswap gui
```

This installs two commands: `rigswap` (the command line) and `rigswap-gui` (the app). Next time, activate the environment and run `rigswap gui` again.

## Updating

```bash
cd RigSwap
git pull
pip install -e .
```

Your setups, games and saved configs aren't stored in this folder, so updating never touches them. See [where your data lives](Safety-and-Backups#where-your-data-lives).

## Uninstalling

1. If you turned on **Start at login**, turn it off first (tray icon → **Start at login**, or `rigswap autostart off`).
2. Delete the `RigSwap` folder.
3. To remove your saved configs too, delete RigSwap's data folder: `%LOCALAPPDATA%\rigswap` on Windows, `~/.local/share/rigswap` on Linux.

Your games and their live settings are never changed by uninstalling.

Next: [Getting Started](Getting-Started)
