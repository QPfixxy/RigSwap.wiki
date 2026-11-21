# Installation

## Download (recommended)

Every release has ready-made packages on the [Releases page](https://github.com/QPfixxy/RigSwap/releases). The first release is coming soon; until then, [install from source](#install-from-source).

### Windows

1. Download `RigSwap-<version>-windows-x64-setup.exe` (or `-arm64-` for Windows on ARM, e.g. Snapdragon handhelds).
2. Run it. It installs just for you, into `%LOCALAPPDATA%\Programs\RigSwap`, without asking for administrator rights.
3. Optional: tick **Add the rigswap command to PATH** to use the [command line](Command-Line-Reference).

To update, run the new installer. To uninstall, use **Settings → Apps**. Your saved configs are kept either way, and the installer asks you to close RigSwap first if it's running.

### Linux

1. Download `RigSwap-<version>-linux-x86_64.AppImage` (or `-aarch64` for ARM).
2. Make it executable: `chmod +x RigSwap-*.AppImage` (or tick *Allow executing as program* in your file manager).
3. Run it.

The command line is built in: `./RigSwap-*.AppImage cli hardware`, `./RigSwap-*.AppImage cli watch`, and so on. **Start at login** points at the AppImage file, so keep it somewhere permanent (for example `~/Applications`) before turning that on.

A Flatpak is planned.

## Install from source

### What you need

- **Windows 11** (x64 or ARM64; Windows 10 should work but hasn't been tested) or **Linux**. macOS runs RigSwap but is only used for development.
- **Python 3.11 or newer.**
  - Windows: install it from [python.org](https://www.python.org/downloads/) or with `winget install Python.Python.3.13`.
  - Linux: usually already installed. On Ubuntu and Debian you may also need `sudo apt install python3-venv`.
- **Git**, to download the code (or download the ZIP from the GitHub page instead).

No administrator rights are needed, now or when RigSwap runs.

### Install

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

---

### Updating

```bash
cd RigSwap
git pull
pip install -e .
```

Your setups, games and saved configs aren't stored in this folder, so updating never touches them. See [where your data lives](Safety-and-Backups#where-your-data-lives).

### Uninstalling

1. If you turned on **Start at login**, turn it off first (tray icon → **Start at login**, or `rigswap autostart off`).
2. Delete the `RigSwap` folder.
3. To remove your saved configs too, delete RigSwap's data folder: `%LOCALAPPDATA%\rigswap` on Windows, `~/.local/share/rigswap` on Linux.

Your games and their live settings are never changed by uninstalling.

Next: [Getting Started](Getting-Started)
