# Finding Config Files

To swap a game's settings, RigSwap needs to know where the game keeps them: a file, a folder, or a registry key. It finds them in this order:

1. **The game config database** (optional): a free, community-maintained list of where more than 12,000 games keep their files (the [Ludusavi manifest](https://github.com/mtkennerly/ludusavi-manifest), compiled from [PCGamingWiki](https://www.pcgamingwiki.com/)).
2. **Engine rules**: RigSwap recognises Unreal Engine, Unity and Source games by itself.
3. **[Learn mode](Learn-Mode)**: watch what changes while you change a setting.
4. **By hand**: add a file, folder or registry key yourself.

Steps 1 and 2 run automatically when you import games, and again whenever you click **Find automatically**. Their results are merged without duplicates, and the message tells you where each find came from.

## Settings vs. saves

Some games keep save files right next to their settings. Swapping those would roll your progress back every time you switch, so RigSwap is careful:

- Paths listed as **settings only** are added automatically.
- Folders or registry keys that hold **settings and saves together** are only *suggested*. If you add one, RigSwap asks you which files count (see [Choosing files](#choosing-which-files-in-a-folder-count)).
- Switching **never deletes** anything. It only writes the files in the saved copy.

## The game config database

RigSwap asks once before downloading it (about 17 MB). After that it checks for updates in a fraction of a second and only downloads again when it has changed. Nothing is sent about you or your games; it's a plain download from GitHub.

It's optional: if you say no when RigSwap asks, engine rules, Learn mode and manual adding still work. You can download it later with `rigswap manifest update`.

```bash
rigswap manifest update      # download or update it
rigswap manifest info        # is it downloaded, and how many games it knows
```

## Engine rules

| Engine | Recognised by | What RigSwap uses |
|---|---|---|
| **Unreal Engine** 4/5 | A project folder with `Content/Paks` or `Binaries` | `Saved/Config/Windows` (or `WindowsNoEditor`, `WinGDK`, `Linux`) under AppData, `Documents\My Games` or the install folder. Only `GameUserSettings.ini`, `Engine.ini` and `Scalability.ini`, so keybindings and saves aren't touched. |
| **Unity** | A `<Game>_Data` folder or `UnityPlayer.dll` | Its preferences in the registry (`HKCU\Software\<Company>\<Product>`), limited to Unity's own display values (resolution, fullscreen, quality level). Widen it with **Choose values…** for game-specific settings. |
| **Source** | A mod folder with `gameinfo.txt` | `<mod>/cfg/video.txt` |

Unity games on native Linux keep settings and saves in a single `prefs` file, so RigSwap explains that instead of adding it.

## Adding by hand

In a game's details panel:

- **Add file…**: a single config file.
- **Add folder…**: a whole folder. RigSwap asks which files in it count.
- **Add registry key…**: see [Registry Settings](Registry-Settings).

[PCGamingWiki](https://www.pcgamingwiki.com/) lists the config location for most games, under *Configuration file(s) location*.

## Choosing which files in a folder count

![Choosing which files in a config folder count](https://github.com/QPfixxy/RigSwap/raw/main/docs/images/folder-files.png)

Select a folder and click **Choose files…**:

- **Include**: only these files, e.g. `*.ini`. Leave empty for every file.
- **Exclude**: never these, e.g. `saves/*, *.sav`.

Patterns are matched against each file's path inside the folder, and also against its name alone, so `*.ini` matches `settings.ini` in any sub-folder. For registry keys, the same dialog chooses **values** (see [Registry Settings](Registry-Settings)).

Changing a game's locations or patterns makes its saved copies out of date: switching skips the game until you save its copies again.
