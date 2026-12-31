# Kingdom Two Crowns Mods — Free Windows Mod Launcher

Kingdom Mod Workshop is an unofficial fan-made project for **Kingdom Two Crowns** on Windows x64. This free mod launcher bundles two custom Challenge Islands mods: **Qingya Dao (青崖问道, also called Qingya Wendao)**, a sword-immortal adventure inspired by Chinese cultivation fantasy, and **Lost Mech (失落机甲)**, a mech-themed challenge. Choose a mod in the launcher, then open its island in the game.

[Download the latest free Windows launcher](https://github.com/2004liangle/kingdom-mod-launcher/releases/latest) · [Watch the English gameplay demo](https://youtu.be/QkZvE5x2lZo) · [Kingdom Mod Workshop on YouTube](https://www.youtube.com/@KingdomModWorkshop)

## Which mods are included?

| Mod | Version bundled with launcher v2.2.4 | What to expect |
| --- | --- | --- |
| Qingya Dao (青崖问道 / Qingya Wendao) | 2.3.0089 | A sword-immortal-themed Challenge Island featuring flying-sword movement and sword-formation gameplay. [English gameplay demonstration with English subtitles](https://youtu.be/QkZvE5x2lZo). |
| Lost Mech (失落机甲) | 0.5.0078 | A separate mech-themed Challenge Island, selectable from the same launcher. |

## Download and compatibility

- **Latest release:** [GitHub Releases](https://github.com/2004liangle/kingdom-mod-launcher/releases/latest)
- **Current public launcher:** v2.2.4 for Windows x64, approximately 185 MiB.
- **Required game:** a legitimate installed Steam copy of [Kingdom Two Crowns](https://store.steampowered.com/app/701160/). The base game is not included. Applicable DLC must be owned separately.
- **Launcher language:** Chinese. This English guide explains the main controls. Windows WebView2 is used when available.
- **Game updates:** compatibility can change when the base game updates. The listed versions above refer to the launcher and the included mods, not a guaranteed range of compatible base-game versions. Other platforms and multiplayer compatibility are not confirmed here.

Download the **EXE** under the latest release's **Assets**, not the automatically generated Source code ZIP or TAR archive. This repository hosts the public distribution documentation and release files, not the mod implementation source code.

## How to install and play

1. Back up your game saves and close Kingdom Two Crowns.
2. Download `KingdomModLauncher-2.2.4-Windows-x64.exe` from the release assets (or the corresponding EXE for a newer published release).
3. Place the launcher in a separate, writable folder and run it.
4. If the Steam game is not detected automatically, click **游戏路径** (Game path). Select the folder containing `KingdomTwoCrowns.exe`.
5. Select **青崖问道** (Qingya Dao / Sword Immortal) or **失落机甲** (Lost Mech).
6. Click **启动游戏** (Launch game).
7. In the game, open **Challenge Islands** and choose the corresponding mod island.

The launcher creates a `LauncherData` folder beside the EXE. Keep it with the executable if you move the launcher. Do not share this folder or your save files.

## Updates and file integrity

The launcher checks for updates online; downloading starts when you select the update arrow. Close the game before updating. Use the [latest release](https://github.com/2004liangle/kingdom-mod-launcher/releases/latest) to find the current downloadable package and release notes.

The v2.2.4 EXE is not digitally code-signed. Its published SHA-256 checksum is:

```text
4de2b019833d24ded669c8354117be4980d2c7d9ec9d1a5e502311ed9e1bd258
```

For a newer release, use that release's own `SHA256SUMS.txt`. Verify the downloaded file before deciding whether to run it; leave security software enabled.

## Frequently asked questions

**Is this free?**  
Yes. The launcher and included fan mods are offered as free downloads. They are not a free copy of the commercial base game.

**Do I need to download both mods separately?**  
No. The published v2.2.4 Windows EXE bundles both mods in the same launcher. Select the one you want to play.

**Why can't the launcher find my game?**  
Make sure the Steam game is installed, then select its actual installation directory with **游戏路径** (Game path).

**What if the launcher or game fails after an update?**  
Keep a backup of your saves, close the game, and check the release notes for the current build. Do not assume that every base-game update or combination of mods is supported.

**Where can I watch the mod in action?**  
Watch [the Qingya Wendao English gameplay video](https://youtu.be/QkZvE5x2lZo) on the [Kingdom Mod Workshop channel](https://www.youtube.com/@KingdomModWorkshop). The channel profile links to the latest launcher download.

**Where can I report an issue?**  
Use the [repository's Issues page](https://github.com/2004liangle/kingdom-mod-launcher/issues). Include your launcher version, mod version, game version, Windows version, and a description of what happened. Please omit personal information and do not upload save files or `LauncherData`.

## About Kingdom Mod Workshop

A little workshop for game mods, pixel art and creative experiments. Follow our [YouTube channel](https://www.youtube.com/@KingdomModWorkshop) for gameplay and development progress.

This is unofficial, non-commercial fan content. It is not affiliated with or endorsed by Raw Fury or Fury Studios. All game IP belongs to its respective owners. Use a legitimate game installation and comply with the [Kingdom fan content policy](https://kingdomthegame.com/fan-content-policy/).
