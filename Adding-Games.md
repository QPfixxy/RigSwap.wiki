# Adding Games

## Importing from your launchers

**Import games** (or `rigswap import`) finds installed games and lists them with a tick box each. Games already in RigSwap are greyed out; importing never creates duplicates, and never changes a game you added by hand.

![The Import games checklist](https://github.com/QPfixxy/RigSwap/raw/main/docs/images/import-games.png)

| Launcher | Windows | Linux | What RigSwap reads |
|---|:-:|:-:|---|
| **Steam** | ✓ | ✓ | Every Steam library (`libraryfolders.vdf`), including Flatpak and Snap Steam on Linux, and each game's Proton prefix |
| **Epic Games** | ✓ | | The launcher's install manifests (DLC and unfinished installs are skipped) |
| **GOG** | ✓ | | GOG's install entries in the registry (DLC is skipped) |
| **Heroic** (GOG, Epic, Amazon) | | ✓ | Heroic's installed-game lists and each game's Wine prefix (native and Flatpak Heroic) |
| **Lutris** | | ✓ | Lutris's game list (read-only) and each game's Wine prefix (native and Flatpak Lutris) |
| **Found by Windows** | ✓ | | The Xbox Game Bar's own list of games Windows has recognised, from any launcher |

**Found by Windows** entries start **unticked**: that list also contains some apps that aren't games. Tick the ones you want.

After importing, RigSwap looks for each new game's config files right away. See [Finding Config Files](Finding-Config-Files).

Run the import again after installing new games: existing games keep everything, and only their install folders are refreshed if they moved.

## Adding a game by hand

**Add game…** (or `rigswap game add`) works for anything: games from other launchers, emulators, DRM-free games.

- **Name**: anything you like.
- **Install folder** and/or **Executables**: optional, but recommended. RigSwap uses them to see whether the game is running, and never swaps settings while it is. An executable can be a full path or just a file name like `eldenring.exe` (file names also match games running under Proton or Wine).
- **Poster**: optional image for the game's card. Steam games get theirs from Steam automatically.

If RigSwap can't tell whether a game is running (no install folder or executables), it still switches it, but warns you.

Then tell RigSwap where the game's settings are: **Find automatically**, **Learn…**, or add them by hand. See [Finding Config Files](Finding-Config-Files).

## Posters

Steam games use the artwork Steam has already downloaded (or the custom art you set in Steam), so no internet access is needed. Other games show a coloured card with their initials unless you pick a poster image in **Edit…**.
