# Linux, Proton and Wine

RigSwap is built for Linux gaming as much as Windows: native Linux games, Windows games under Proton, and games run through Heroic or Lutris.

## Where RigSwap looks

| | Location |
|---|---|
| Steam | `~/.local/share/Steam` (and the `~/.steam/steam` link), Flatpak Steam in `~/.var/app/com.valvesoftware.Steam`, Snap Steam |
| Heroic | `~/.config/heroic`, or Flatpak Heroic in `~/.var/app/com.heroicgameslauncher.hgl` |
| Lutris | `~/.local/share/lutris`, or Flatpak Lutris in `~/.var/app/net.lutris.Lutris` |

## Prefixes

A Windows game on Linux runs inside a **prefix**: a folder that looks like a Windows drive (`drive_c`) with its own registry. Its settings live inside it, for example:

```
~/.local/share/Steam/steamapps/compatdata/1245620/pfx/drive_c/users/steamuser/AppData/Roaming/EldenRing/GraphicsConfig.xml
```

- **Steam (Proton)**: `steamapps/compatdata/<app id>/pfx`, with the Windows user folder `steamuser`.
- **Heroic and Lutris (Wine)**: wherever the launcher keeps the game's prefix, with the Windows user folder named after your Linux user.

RigSwap finds each game's prefix when importing, and looks inside it for settings, including the prefix's registry ([Registry Settings](Registry-Settings)). Folder names inside a prefix don't always match the capitalisation Windows would use, so RigSwap matches them regardless of case.

## Native Linux games

These keep settings in your home folder, usually `~/.config/<game>` or `~/.local/share/<game>`. Unreal games use `~/.config/Epic/<Project>`, and Unity games `~/.config/unity3d/<Company>/<Game>`.

## Automatic switching on Linux

eGPU detection uses the kernel's `removable` attribute (Linux 5.12 or newer). Check what RigSwap sees with `rigswap hardware`; on older kernels an eGPU may show as **(unknown)**, so use the **GPU name contains** condition instead.

**Start at login** adds a standard autostart entry for desktop sessions. For a session without a tray (a gaming mode, or SSH), use the background service:

```bash
rigswap autostart on --headless     # systemd user service running 'rigswap watch'
systemctl --user status rigswap-watch
rigswap autostart off --headless
```

## Bazzite and SteamOS-style systems

These are main targets. RigSwap hasn't been tested on them yet, so reports are very welcome ([open an issue](https://github.com/QPfixxy/RigSwap/issues)). A Flatpak build, the natural way to install apps there, is planned in Phase 5 of the [roadmap](https://github.com/QPfixxy/RigSwap/blob/main/ROADMAP.md).
