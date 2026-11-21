# Safety and Backups

RigSwap writes to your games' settings, so it's built to never lose anything.

## What RigSwap will never do

- **Swap settings while a game is running.** If an affected game is running, nothing changes and RigSwap tells you which game to close. For automatic switching, it waits until you close the game.
- **Delete files or registry values** from your games' config folders and keys. Switching only writes what's in the saved copy.
- **Leave a half-written file.** Every file is written to a temporary copy first and then swapped in one step, so a crash or power cut leaves either the old file or the new one.
- **Leave a half-finished switch.** If anything fails partway through, every game already switched is put back.
- **Need administrator rights**, or change anything outside your games' settings and its own data folder.
- **Send anything about you or your games** anywhere. The only network access is downloading the game config database, and only if you agree.

## How it tells a game is running

- A process is running from the game's **install folder**, or
- A process matches one of the game's **executables** (a full path, or a file name like `eldenring.exe`). Games running under Proton or Wine are recognised from Wine's command line.
- For games whose settings are in a Proton or Wine prefix's **registry**, the prefix's `wineserver` must have stopped too. See [Registry Settings](Registry-Settings#proton-and-wine-close-the-game-fully).

Games added by hand without an install folder or executables can't be checked; RigSwap warns you when switching them. Add one with **Edit…**.

## Backups and undo

Before every switch or restore, RigSwap copies exactly the files and registry values it's about to change. That backup is used to:

- **Roll back** automatically if the switch fails partway through.
- **Undo** a switch: puts every file and value back, removes anything the switch created, and makes the previous setup active again.

The last 20 operations are kept, so you can undo several in a row.

## Where your data lives

| | Windows | Linux |
|---|---|---|
| Everything RigSwap stores | `%LOCALAPPDATA%\rigswap` | `~/.local/share/rigswap` |

Inside it:

- `library.json`: your setups and games. The previous version is kept as `library.json.bak`.
- `snapshots/`: each game's saved copy per setup.
- `backups/`: the backups used by undo and rollback.
- `manifest/`: the game config database, if downloaded.

Set the `RIGSWAP_DATA_DIR` environment variable to keep it somewhere else (for example on a USB stick for a portable install).

RigSwap never stores anything inside your game folders. If `library.json` is ever damaged, RigSwap refuses to start rather than replace it, so you can restore `library.json.bak`.
