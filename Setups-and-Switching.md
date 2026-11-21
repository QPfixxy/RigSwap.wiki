# Setups and Switching

## Setups

A **setup** is a way you play, such as `Handheld` or `eGPU Dock`. Each game keeps **one saved copy of its settings per setup**. The setup that's currently in effect is the **active** one (highlighted at the top of the window).

Right-click a setup at the top for more:

| Action | What it does |
|---|---|
| **Use automatically when…** | When to switch to it by itself. See [Automatic Switching](Automatic-Switching). |
| **Save every game's current config…** | Saves every game's current settings as this setup's copy. |
| **Lock** / **Unlock** | See [Locked setups](#locked-setups). |
| **Move left** / **Move right** | The order setups are checked in for automatic switching. |
| **Rename…**, **Remove…** | Removing a setup deletes its saved copies; your games' live settings aren't touched. |

## Saving

**Save current** (in a game's details panel) copies the game's settings as they are right now into that setup's copy, replacing the previous one. RigSwap asks before replacing an existing copy.

## Switching

Clicking a setup at the top:

1. Checks that none of the affected games are running. If one is, nothing changes and RigSwap tells you which game to close.
2. Saves each game's current settings back into the setup you're leaving (unless that setup is locked).
3. Backs up the files it's about to overwrite.
4. Puts each game's saved copy for the new setup in place.

Games without a copy for the new setup are left as they are. If a game's config locations changed since its copy was saved, that game is skipped, and RigSwap tells you to save it again.

If anything fails partway through, every game already switched is put back, so you never end up half-switched.

## Undo

**Undo switch** puts back every file and registry value from before the last switch (or restore), and makes the previous setup active again. RigSwap keeps the last 20 operations, so you can undo several times in a row.

## Changed since saved

RigSwap compares a game's live settings with the active setup's saved copy. When they differ, the game shows **Changed since saved** in its details panel. Usually that's just you tweaking settings while playing; those tweaks are saved into the setup when you switch away.

Sometimes it's not you: a game update or cloud sync can overwrite settings. **Restore saved** puts the saved copy back (and can be undone like a switch). From the command line, `rigswap status` lists every game that changed.

## Locked setups

A **locked** setup is never overwritten when you switch away from it, so a known-good config stays exactly as saved. You can still update it deliberately with **Save current**.

When the active setup is locked and some games' settings changed while RigSwap was closed, RigSwap offers to put the saved copies back the next time it starts.
