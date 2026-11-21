# Learn Mode

For a game that neither the game config database nor RigSwap's engine rules recognise, **Learn mode** finds its settings by watching what changes while you change one.

![Learn mode results](https://github.com/QPfixxy/RigSwap/raw/main/docs/images/learn-mode.png)

## Using it

1. Select the game and click **Learn…** (in **Config files and folders**), then **Start**. RigSwap takes a first look; it only takes a moment.
2. Start the game, **change one graphics setting** (resolution is a good one, because every game saves it), apply it, and **quit the game**. Many games only write their settings when they close.
3. Back in RigSwap, click **I've changed a setting**.
4. RigSwap lists what changed. Likely matches are ticked; check the list and click **Add ticked**.

From the command line:

```bash
rigswap learn "Hollow Knight"          # asks you to press Enter after playing
rigswap learn "Hollow Knight" --yes    # adds the likely matches without asking
```

## What RigSwap looks at

The usual places games keep settings, for where the game runs:

- **Windows**: AppData (Roaming, Local, LocalLow), Documents, Saved Games, the install folder, and your registry (`HKEY_CURRENT_USER\Software`).
- **Proton or Wine games on Linux**: the same folders inside the game's prefix, and the prefix's registry.
- **Native Linux games**: `~/.config`, `~/.local/share` and the install folder.

It only records each file's size and modification time, so a scan takes about a second.

## Keeping out the noise

Other programs keep writing files while you play: browsers, caches, logs, launchers. So RigSwap:

- **Skips** caches, logs, temp folders, crash dumps, other apps' folders, large files, and registry areas that change on their own (Microsoft's, Steam's, Wine's).
- **Ticks** a change only if it's a config-type file (`.ini`, `.cfg`, `.json`, `.xml` and similar) **and** it's in the game's folder or has the game's name in its path. Everything else is listed unticked for you to judge.

## What gets added

Learn mode adds as little as possible:

- **Each changed file on its own**, never its whole folder.
- **Registry changes** become the key with **only the values that changed**, so anything else stored there (like saves) isn't swapped.

## If nothing is found

- Make sure the setting was **applied** and the game was **closed**.
- Click **Look again**; RigSwap keeps its first look, so you don't have to start over.
- Some games keep settings in the cloud or in places Learn mode doesn't look. Add them by hand ([Finding Config Files](Finding-Config-Files#adding-by-hand)).
