# Getting Started

This walks through a first run: two setups, your games, and a first switch. It takes about ten minutes, most of it spent in your games' option menus.

Start the app with `rigswap gui` (see [Installation](Installation)).

## 1. Add your setups

Click **+** next to **Setup** at the top and name your first setup, for example `Handheld`. Add a second one, for example `eGPU Dock`.

A setup is a way you play. You can have as many as you like: `Laptop on Battery`, `TV`, `Docked 1440p`.

## 2. Import your games

Click **Import games**. RigSwap lists the installed games it found in Steam, Epic Games, GOG, Heroic and Lutris, plus games Windows itself has recognised. New games are ticked; click **Import**.

The first time, RigSwap asks whether to download the **game config database** (about 17 MB). It lists where more than 12,000 games keep their settings, so say yes unless you'd rather not. RigSwap also recognises Unreal, Unity and Source games by itself, with or without the database.

Games that aren't in any launcher can be added with **Add game…**. See [Adding Games](Adding-Games).

## 3. Check each game's config files

Click a game. Its details panel shows:

- **Setups**: whether a copy of its settings is saved for each setup.
- **Config files and folders**: where its settings live. Most games are filled in automatically.
- **Running check**: how RigSwap tells the game is running (it never swaps settings under a running game).

If **Config files and folders** is empty, click **Find automatically**. If that finds nothing either, use **Learn…** ([Learn Mode](Learn-Mode)), or add the file, folder or registry key by hand.

## 4. Save a copy for each setup

For one game:

1. Start the game, set it up the way you want it **handheld** (say 800p, low), and quit.
2. In RigSwap, click **Save current** next to **Handheld**.
3. Start the game again, set it up for the **dock** (say 4K, ultra), and quit.
4. Click **Save current** next to **eGPU Dock**.

The game's card now says **Ready for all 2 setups**. Repeat for your other games. To save every game's current settings for a setup at once, right-click the setup at the top and choose **Save every game's current config…**.

## 5. Switch

Click **Handheld** at the top. Every game's settings are swapped to their Handheld copy in one step. Click **eGPU Dock** to switch back.

From now on, any change you make to a game's settings is saved back into the setup you're leaving when you switch, so your tweaks are never lost.

## 6. Optional: switch automatically

Right-click **eGPU Dock**, choose **Use automatically when…**, set **External GPU** to **Connected**, and click OK. Do the same for **Handheld** with **Not connected**. Then turn on **Auto-switch** at the top.

RigSwap now switches by itself when you dock or undock. See [Automatic Switching](Automatic-Switching).

## Made a mistake?

**Undo switch** puts back every file from before the last switch. Nothing is ever deleted; see [Safety and Backups](Safety-and-Backups).
