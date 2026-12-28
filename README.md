# Assassin's Creed: Altaïr's Chronicles Revived

[![Main menu](screenshots/main-menu.png)](screenshots/main-menu.png)

> Assassin's Creed is a trademark of Ubisoft. The mobile game is by Gameloft. This is a non-commercial fan project, not affiliated with Ubisoft or Gameloft. The game was pulled from the stores years ago.

## Status: 100%

`████████████████████` **All 52 steps in my plan are done.** The game installs, starts and plays, and all 14 levels open.

**[⬇ Download the latest version](https://github.com/RedMemories/AssassinsCreedAltairsChroniclesRevived/releases/latest)**

- **First install:** `AltairRevived.apk`, game data included.
- **Updates:** `AltairRevived-update.apk`, installed over the game. Your saves are kept.

## What I did

I didn't remake the game and I didn't touch the gameplay. The story, the levels and the enemies are the original ones (version 3.4.6 of the HD game).

As with 9mm and Iron Man 3, I recompiled the whole engine to 64-bit code ahead of time: all 2,725 of its functions, rebuilt for today's phones. The game now runs as a native 64-bit app.

Once it was running, I gave it the treatment it deserves on a modern phone:

- **60 fps.** The original ran at 20. The game speed is still right: the engine keeps its own pace, and the frames in between are filled in, so the movement is smooth and nothing runs faster.
- **Full screen at the screen's native resolution**, edge to edge on today's tall displays. Menus, films, minigames and touch controls are adapted too, without stretching the 3D scene.
- **4x anti-aliasing** on Snapdragon, so Altaïr and the cities have clean edges.
- **Textures on every GPU.** The game's textures are in PVRTC, a format only old PowerVR GPUs read: they're decoded on the fly.
- **No stutter in fights**: sound effects used to freeze the picture for a moment every time one played.
- **Settings**: long-press the game icon → **Settings**: anti-aliasing (automatic, on or off) and the frame rate limit (60, the screen's maximum up to 120, or 30).
- **Controller support**: the original only had touch controls. The buttons are listed below.
- **Crash reports**: if the game crashes or freezes, a report is saved on the phone. Nothing is sent anywhere.

[![Streets](screenshots/streets.png)](screenshots/streets.png)

## Offline, no ads

The game is fully offline, with no ads and no tracking. The old downloader, which needed servers that no longer exist, is gone, and so is the "more games" button. The game data is packed inside the app, so there's nothing to download separately.

The only thing the app will ever ask the internet is whether a new version is out: once a day, and only to GitHub.

[![Shop](screenshots/shop.png)](screenshots/shop.png)

## Controller

| Button | In the game |
|---|---|
| Left stick or D-pad | Move (tilt a little to walk, all the way to run) |
| A | Jump |
| X / Y | Light / heavy attack |
| R1 or R2 | Parry |
| B | Extra action, when the game shows it |
| L1 | Choose a weapon |
| L2 | List of moves |
| Select | Map and upgrades |
| Start | Pause, or skip a scene |

In menus and minigames the stick moves a pointer: **A** taps (hold it to drag) and **B** goes back. During a scene, **A** moves the dialogue forward.

## Tested so far

- **Galaxy S26 Ultra** (Android 17): clean install, a new game, both minigames and the controller, at 60 fps.
- **A phone with a Snapdragon 8 Gen 2** (Android 15): clean install, a new game, all 14 levels opened one by one, both minigames, the films, the ending, saves, and an update installed over the game.
- **A phone without a Snapdragon chip**: a short play test. It seems to work.

What I haven't done yet: play the whole story from start to finish, and try real controllers. So far I've only used a simulated Xbox controller.

It needs a 64-bit Android phone with **Android 10 or newer**.

[![Village](screenshots/village.png)](screenshots/village.png)

## Credits

Revived by **RedMemories**

Thanks to the [dynarmic](https://github.com/azahar-emu/dynarmic) project: its ARM decoder is the base of the recompiler. The signature on the main menu uses the [Cinzel](https://github.com/NDISCOVER/Cinzel) font (SIL Open Font License).

Original game by Gameloft, based on Ubisoft's Assassin's Creed.

## 🎮 What should I revive next?

Request a game or vote for the next one on **[redmemories.it](https://www.redmemories.it)**: the most voted games are the first ones I look at.

## ☕ Support my work

If you enjoy my projects and would like to support my work, you can send a tip in **USDC on the Polygon network**. Every project I create is and will always remain free, but any support is greatly appreciated and helps me keep working on new projects and improvements.

```
0x0e1C11ccA29E9D2AAa9384eE0d5464f4d079E61D
```

⚠️ Send only **USDC on Polygon** to this address: other tokens or networks could be lost.

Thank you for your support! ❤️
