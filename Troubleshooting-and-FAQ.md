# Troubleshooting and FAQ

## Switching

**"Close these games first", but the game is closed.**
Something is still running from the game's folder, often a launcher or crash reporter that stays open. Check Task Manager (or `ps`) for anything in the game's install folder. For Proton and Wine games with registry settings, wait a few seconds after quitting: Wine's `wineserver` shuts down shortly after the game.

**A game was skipped: "its config locations changed since it was saved".**
You added, removed or changed one of the game's config locations (or its include/exclude patterns) after saving. Its saved copies no longer match, so RigSwap skips it rather than guess. Set the game up for each setup again and click **Save current**.

**A game's settings didn't change after switching.**
- Does the game have a saved copy for that setup? Its details panel shows **Not saved** if not.
- Some games only read their settings at startup: restart the game.
- Some games keep settings in more than one place. Try [Learn mode](Learn-Mode) to find the rest.
- Some games sync settings through the cloud and overwrite local changes. Turning off cloud sync for settings (in the game or launcher) usually fixes it.

**I switched by mistake.**
Click **Undo switch** (or `rigswap undo`).

**"Changed since saved" keeps appearing.**
That's normal while you play: it means your current settings differ from the setup's saved copy. They're saved into the setup when you switch away. If you want a setup's copy to never change, lock the setup.

## Automatic switching

**My eGPU shows as "(unknown)".**
On Linux this usually means a kernel older than 5.12; on Windows, a driver that doesn't report a removal policy. Use the **GPU name contains** condition with part of the eGPU's name instead. `rigswap hardware` shows the names.

**It doesn't switch when I dock.**
- Is **Auto-switch** on (green)?
- Run `rigswap hardware` while docked: does it say **Matching setup: eGPU Dock**? If not, check the setup's conditions and their order (setups are checked left to right).
- Is a game running? RigSwap waits until you close it.

**Does it work in Steam's Game Mode / Big Picture?**
The app needs a desktop for its tray icon. For sessions without one, use the Linux background service: `rigswap autostart on --headless`.

## Finding games and settings

**A game wasn't found by Import games.**
See which launchers are supported in [Adding Games](Adding-Games). You can always add a game with **Add game…**.

**Find automatically found nothing.**
The game isn't in the game config database and its engine isn't recognised. Use [Learn mode](Learn-Mode), or look up the config location on [PCGamingWiki](https://www.pcgamingwiki.com/) and add it by hand.

**The game config database won't download.**
It's downloaded from GitHub (raw.githubusercontent.com), so check that the address isn't blocked. Everything else in RigSwap works without it.

## General

**Does RigSwap need administrator rights?** No, never.

**Does it send any data?** No. The only network access is downloading the game config database, if you agree to it.

**Is it safe for my saves?** RigSwap never deletes files, and folders or registry keys that mix settings with saves are only added when you choose to, with patterns to keep saves out. Still, back up saves you care about, as with any tool that changes game files.

**Where are my saved settings?** In RigSwap's data folder; see [Safety and Backups](Safety-and-Backups#where-your-data-lives).

**Something else is wrong.**
[Open an issue](https://github.com/QPfixxy/RigSwap/issues) with what you did and what happened. The output of `rigswap hardware` and `rigswap game show "<game>"` helps a lot.
