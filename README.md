# PC Mate

A free Windows 10 / 11 assistant for gamers. See what fills your drive, check whether your PC can run a game, plan a new build, and clean up without losing files. Guides for Where Winds Meet and GTA 6 are built in.

**[⬇️ Download the latest version](https://github.com/danono-studio/PCMate/releases/latest)** · Version 2.5.3 · 64-bit · Traditional Chinese, Simplified Chinese, English

![Home page](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-home.png)

## ✨ What it does

**Your PC**
- 💽 **What fills my drive**: a map of your biggest folders, with plain words on what each one is.
- 📅 **Weekly report**: what grew since last week.
- 🧹 **Junk cleanup**: only safe items are ticked, and files go to the Recycle Bin.
- 🎬 **Video cleanup**: finds game recordings and other videos that take up space.
- 🧩 **Build me a PC**: up to three builds for your budget at a shop’s current prices (CoolPC in Taiwan, Umart and PLE in Australia), with brands, part swaps and a check that everything fits.
- 📊 **Live values and refresh rate test**: what your processor and graphics card are doing now, and how many Hz really reach your screen.
- 🔧 **Hardware**: parts, benchmark, performance ranking, upgrade simulator and price history in Taiwan.
- 🌈 **RGB lighting** (through OpenRGB): effects per zone, saved looks, and automatic switching for games, the night and a locked PC.
- 🔄 **Updates, memory, startup apps and an internet speed test.**

**Games**
- 🎮 **Game library**: size, covers and save locations across Steam, Epic, Xbox, GOG, EA, Ubisoft and Battle.net.
- 🖥️ **Game compatibility**: compares a game’s requirements with your PC.
- ⚡ **Get ready to play**: closes the background apps you pick and reopens them later.
- 🎛️ **Game settings check**: sees whether settings such as your screen’s refresh rate are right. It changes nothing.
- 📰 **Game update news**: tells you when a Steam game was updated and shows the official post. Off until you turn it on.

**Where Winds Meet**
- 🐲 **Gear rating**: drop in screenshots of your gear to get a rating, the affixes to replace and an estimated damage gain.
- 🔄 **Retuning advice and spare gear box**: which affix to retune, and the best set from up to 30 spare items.
- 🎯 **Gameplay analysis**: prepares a prompt and picture sheets for the AI you already use, then keeps the scores and mistakes.
- 🚢 **Boat cost calculator**: what the Mirage and Radiance Boats still need, and roughly what that costs in seven currencies.

**GTA 6 guide**
- 🌴 **Cars, people, missions, bases, jewelry stores and collectibles**, with search and check marks. Story you have not reached stays hidden. Fan-made and unofficial.

| What fills my drive | Hardware | Build me a PC |
|---|---|---|
| ![Drive map](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-space.png) | ![Hardware](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-hardware.png) | ![Build me a PC](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-build.png) |

| Gear rating | GTA 6 guide |
|---|---|
| ![Gear rating](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-gear.png) | ![GTA 6 guide](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-gta6.png) |

<sub>Screenshots show sample data.</sub>

## 📥 How to install

**Installer (recommended)**
1. Open **[Releases](https://github.com/danono-studio/PCMate/releases/latest)** and download `PCMate_Setup_v2.5.3_x64.exe`.
2. Run it and follow the steps. No administrator rights are needed to install; you can pick the folder.
3. Open PC Mate from the Start menu. To remove it: Settings → Apps → Installed apps → PC Mate.

**Portable (no install)**
1. Download `PCMate-v2.5.3-win-x64.zip` from the same page.
2. Right-click the zip and choose **Extract All**. Do not run it from inside the zip.
3. Open the folder and run `PCMate.exe`.

Both update themselves and share the same settings.

**Windows shows “Windows protected your PC”?** PC Mate is not code-signed yet, so Windows does not recognize it. Choose **More info**, then **Run anyway**. To check your copy first, compare its hash with `SHA256.txt` in the same folder:

```powershell
Get-FileHash .\PCMate.exe -Algorithm SHA256
```

Needs Windows 10 (version 2004 or later) or Windows 11, and Microsoft Edge WebView2, which most PCs already have.

## ❓ FAQ

**Is it free?** Yes, every feature. If you like it, you can [support the author](https://ko-fi.com/danonostudio) by credit card, Apple Pay or Google Pay (on supported devices), or PayPal. The link opens Ko-fi, a website for supporting creators.

**Will it delete my files?** Cleaned files go to the Recycle Bin, and you can restore them until the bin is emptied. Game saves are protected.

**Does it collect data?** Not on its own. PC Mate has no telemetry, and your screenshots and reports stay on your PC. You can choose to contribute a gear set; you see everything in it before it is sent and can delete it later. It goes online to check for updates, read Steam game pages and, if you turn it on, game news, look up prices, run the speed test and open links you choose.

**Why must I update?** Game data and fixes only help if everyone has them. Each download is checked with SHA-256 before it is installed. Without internet, PC Mate works as usual.

**Are the gear rating and damage estimate official?** No. They are based on player sites and player tests, and are meant for boss fights. The duel build has no published target to compare with.

**Will it install drivers or BIOS?** Never. It only links to the maker’s official page.

**Is the source code available?** No. This page holds the app and its documentation.

**Found a problem?** Use the Feedback button in the app, or [open an issue](https://github.com/danono-studio/PCMate/issues).

---

## ⚖️ Legal

You are responsible for what you choose to clean, so keep backups of important files. Game and brand names and cover art belong to their owners and are shown only to identify products. PC Mate is not affiliated with or endorsed by any of them.

© 2026 Danono-Studio. All rights reserved.
