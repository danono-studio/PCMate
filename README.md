# 🐱 PC Mate

A free Windows 10 / 11 assistant for gamers. Rate your Where Winds Meet gear, see what fills your drive, check whether your PC can run a game, and clean up without losing files.

**[⬇️ Download the latest version](https://github.com/danono-studio/PCMate/releases/latest)** · Version 2.3 · 64-bit · Traditional Chinese, Simplified Chinese, English

![Home page](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-home.png)

## ✨ What it does

**Where Winds Meet**
- 🐲 **Gear rating**: drop in screenshots of your gear to get a rating, the affixes to replace and an estimated damage gain.
- 🎯 **Gameplay analysis**: prepares a prompt and picture sheets for the AI you already use, then keeps the scores and mistakes.
- 🚢 **Boat cost calculator**: what the Mirage and Radiance Boats still need, and roughly what that costs in seven currencies.

**Games**
- 🎮 **Game library**: size, covers and save locations across Steam, Epic, Xbox, GOG, EA, Ubisoft and Battle.net.
- 🖥️ **Game compatibility**: compares a game’s requirements with your PC.
- ⚡ **Get ready to play**: closes the background apps you pick and reopens them later.

**Your PC**
- 💽 **What fills my drive**: a map of your biggest folders, with plain words on what each one is.
- 📅 **Weekly report**: what grew since last week.
- 🧹 **Junk cleanup**: only safe items are ticked, and files go to the Recycle Bin.
- 🎬 **Video cleanup**: finds game recordings and other videos that take up space.
- 🔧 **Hardware**: parts, benchmark, performance ranking, upgrade simulator and price history in Taiwan.
- 🔄 **Updates, memory, startup apps, internet speed test and RGB lighting.**

| Gear rating | What fills my drive | Hardware |
|---|---|---|
| ![Gear rating](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-gear.png) | ![Drive map](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-space.png) | ![Hardware](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-hardware.png) |

<sub>Screenshots show sample data.</sub>

## 📥 How to install

**Installer (recommended)**
1. Open **[Releases](https://github.com/danono-studio/PCMate/releases/latest)** and download `PCMate_Setup_v2.3_x64.exe`.
2. Run it and follow the steps. No administrator rights are needed to install; you can pick the folder.
3. Open PC Mate from the Start menu. To remove it: Settings → Apps → Installed apps → PC Mate.

**Portable (no install)**
1. Download `PCMate-v2.3-win-x64.zip` from the same page.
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

**Does it collect data?** No. PC Mate has no telemetry, and your screenshots and reports stay on your PC. It goes online to check for updates, read Steam game pages, look up prices, run the speed test and open links you choose.

**Why must I update?** Game data and fixes only help if everyone has them. Each download is checked with SHA-256 before it is installed. Without internet, PC Mate works as usual.

**Are the gear rating and damage estimate official?** No. They are based on player sites and player tests, and are meant for boss fights. Data for duels is still being collected.

**Will it install drivers or BIOS?** Never. It only links to the maker’s official page.

**Is the source code available?** No. This page holds the app and its documentation.

**Found a problem?** Use the Feedback button in the app, or [open an issue](https://github.com/danono-studio/PCMate/issues).

## 🆕 Changelog

- **2.3**: Shows which game version the gear data covers, refuses gear above level 100, exchanges backups with the phone page, privacy page, report button for wrong numbers.
- **2.2**: Boat cost calculator, Tank and Custom builds, missing affixes no longer raise the gear rating, screenshot picker fixed, clearer Recycle Bin, backups include gear sets and analyses.
- **2.1**: Two weapons of one type (Bellstrike - Bolt) no longer replace each other, clearer Path and build type choice, weapon type on the weapon slots.
- **2.0**: Installer (Setup.exe) next to the portable zip. Ink-wash share card with QR code, AI image prompt, min-attack and dual-switch gear rating, compare a new item, AI import of English and Vietnamese names.
- **1.9.9**: Required updates at startup, gear damage estimate, move names up to 2.5, part price history, weekly report, plain-language folder notes, help on every page.
- **1.9.8**: Donate button. PC Mate moved to danono-studio/PCMate, so v1.9.7 and older must download this version by hand once.
- **1.9.7**: Christmas look with snow and a music box, video thumbnails for game recordings.
- **1.9.6**: Update from the web when the download is slow, release notes in your language.
- **1.9.5**: Game recordings page, starts in your Windows language, What’s new window.
- **1.9.4**: Drive space map, Get ready to play, drive health warnings.
- **1.9.3**: Fixed a cut-off theme panel and text that was too faint.
- **1.9.2**: Frosted glass look in white or dark, safer closing of programs, sturdier settings.
- **1.9.1**: List or card view on every page, Select all in the Recycle Bin.
- **1.9.0**: Cleaned files go to the Recycle Bin, Where Winds Meet found from its official launcher, feedback button.

<details>
<summary><b>1.8.0 and older</b></summary>

#### 1.8.0
- **Built-in updates**: PC Mate tells you when a new version is out and can replace itself after you agree. The download is checked with SHA-256, and no installer is needed.
- **Character totals** (Where Winds Meet): reads the attribute page, checks your three rates against your Path, and shows which item each number comes from.
- **My gear** opens in place, with pictures cut from your own screenshots.
- **Startup apps**: tick what should open with Windows, then apply everything at once.
- **Laptops in the performance ladder**: 40 laptop GPUs and 64 laptop CPUs with public 3DMark scores.
- **AI Coach** page redesigned.
- **New look**: a light White Gold theme by default and a new Black Gold theme, with restrained metal edges in place of the busy brushed finish. The sidebar can fold down to icons, and a custom colour now tints the whole window.
- **Market prices** for your parts in Taiwan, Australia, the US and China, shown in TWD, AUD, USD, RMB, JPY or HKD. US prices are converted from the Taiwan price, with a link to the store search.
- **Internet speed test**: download, upload, latency and jitter (servers by Cloudflare), with a history.
- **Full specifications**: click any processor or graphics card in the performance ladder or the model library. Model names are no longer cut off.
- **Can it run?** now gives a verdict on your whole PC, and shows how far each part is above the recommendation.
- **Memory**: select whole groups, drag over rows, or Shift-click a range.
- **Benchmark**: pressing Start again now starts the run after one confirmation.
- **Mouse side buttons** (and Alt + arrow keys) go back and forward, and a help button lists everything PC Mate can do.

#### 1.7.0
- **Metal finish**: every theme now has brushed panels, bevelled edges and a highlight that follows the pointer.

#### 1.6.3
- **Redesigned gear page** (Where Winds Meet): a card for every item, colour-coded affixes and a review of where your set stands and what to improve.
- **Swap advice**: see which affix on which item to replace, and with what, by comparing your 40 affixes with a published target build for your Path. Damage is not simulated.

#### 1.6.2
- **Gear screenshots are read properly** (Where Winds Meet): fixed Level 100 being read as 700, items landing in the wrong slot, set bonuses counted as affixes, and short affixes such as Power, Momentum and Critical Rate being missed.
- Sending a screenshot again replaces that item instead of adding another one. Numbers that look wrong are left blank for you to fill in.
- Your Path is picked for you when the gear shows it.

#### 1.6.1
- **Level 100 gear** (Where Winds Meet): the gear rate now knows the highest rolls of Tier 100 affixes, including All Mystic Skill DMG Boost. Maximums for HP, Physical Defense and Boost Vs. Player Units are not confirmed yet, so they are left out.
- **New Path moves**: the AI Coach now knows the six officially announced moves of Bellstrike - Bolt, and outdated English move names are corrected from the official notices.
- **Newer CPUs**: official memory speeds for Ryzen 7 9850X3D, Ryzen 9 9950X3D2 and Core Ultra 200S Plus, among others.

#### 1.6.0
- **Gear rate from screenshots** (Where Winds Meet): add a screenshot of each item and PC Mate reads the affixes with the text recognition built into Windows, then estimates your graduation rate and shows which item to replace first. Pictures never leave your PC. It is an estimate based on roll quality (item levels 51 to 96), not an official number.
- **Real move names in the AI Coach** (Where Winds Meet): the prompt lists the official martial arts and moves, and names the AI is not sure about are marked.
- **No surprise restarts**: if an installer tries to restart Windows during updates, PC Mate holds it back and asks you. A restart you approve has a countdown you can cancel. A forced restart cannot be blocked.
- **Export report**: save your device list, benchmark and performance ranking as a PDF or web page, or copy it as text.
- **Brand logos** on the device banners.
- **Update check for PC Mate works out of the box.**

#### 1.5.0
- **New home page**: opens with "What would you like to do?" and lists every feature with a plain description. The menu is grouped the same way, with clearer names.
- **AI Coach**: pick a gameplay clip and an AI you already use. PC Mate copies a prompt made for the game type, opens the AI's site, and turns the reply into a report with mistakes you can jump to in the video, scores and a comparison with your last run. PC Mate uploads nothing itself; you choose what to give the AI.
- For AIs that cannot watch video, it makes time-stamped picture sheets from the clip.
- **My Gear**: keep your gear sets with the graduation rate from a player-made calculator, read affixes from screenshots with your own AI, and compare sets. The coach then shows gear and skill side by side. PC Mate does not work out the rate itself.
- **Easier to use**: a search box on the Home page (Ctrl + K), Undo right after a cleanup, three text sizes, a short first-run guide, and a notification when a long scan finishes.
- **Safer quarantine**: files that could not be restored or deleted stay in the list, and an interrupted cleanup is recovered on the next start.

#### 1.4.0
- **Battery health** on laptops: how much capacity is left compared with new, charge cycles, and plain advice (from the Windows battery report).
- **Startup apps**: turn off programs that start with Windows, one by one or all suggested ones. It can be undone at any time, and security and driver software is locked.
- **Better game fit on laptops**: laptop graphics chips are compared with laptop data only. If there is none, the result is "cannot tell", with a checkbox to estimate from the desktop part instead.

#### 1.3.0
- **Scans keep running** when you open another page, and the results are still there when you come back.
- **Find and sort for me** in Idle Files: it finds your download and installer folders, scans them and sorts the files by risk. Only 🟢 items are ticked, and nothing moves until you confirm.
- **Game pages**: click a game to see its description, release date, developer, screenshots and whether your PC can run it (data from the Steam store).
- **Game fit badges**: every row shows how your PC does, with a 🏆 when everything beats the recommended specs.
- **Brand logos** on the left of each row in the model library.
- **Update all** in the Update Center, with one confirmation and a live status for each app.
- **Delete all permanently** in Quarantine, with a confirmation.

#### 1.2.0
- **Lighting page**: control RAM, GPU, motherboard, keyboard and mouse RGB in one place, with 23 effects (rainbow wave, breathing, comet, fire, aurora, police, heartbeat and more), live previews, speed, brightness and two colours. Devices are scanned automatically, and a Scan button rescans them. PC Mate can start an installed OpenRGB in the background. PC Mate talks to OpenRGB's SDK server (127.0.0.1:6742) with its own client. The whole feature is **off by default**. Animated effects keep playing from the system tray when you close the window, and an optional sign-in setting re-applies your last lighting.
- **Performance ladder**: GPUs and CPUs ranked by gaming (1080p / 1440p / 4K, ray tracing), single- and multi-threaded apps, and Blender rendering. Your parts are highlighted.
- **Upgrade simulator**: pick a new GPU, CPU or memory kit and see the change, plus checks for socket, memory type, slots, channels, the CPU's official memory speed (from AMD / Intel spec pages), BIOS, power supply, cooler and case.
- **Game requirements check**: compares a Steam game's minimum and recommended specs with your PC.
- **Live benchmark**: progress, current and average speed, a running log, the code being run, and a result analysis. It can close the background apps you choose and reopen them afterwards. The power plan is never changed.
- **Safer idle-file cleanup**: every item has a risk level, "select all" picks only 🟢 items, installed apps and game folders are locked, and 🟡 items need an extra confirmation. Documents is now scanned by default.
- **Better peripheral detection**: wireless mice through a dock or receiver, and AIO coolers. Undetected parts can be typed in with suggestions.
- **Brand banners** in the device list, detected from model names and part numbers.
- **Model library**: search 4,121 CPUs, motherboards, graphics cards, memory, SSDs, power supplies, coolers, cases, monitors, keyboards and mice from 23 brands, each with a link to its official page. Names come from the brands' public sitemaps (read only where robots.txt allows), and they also fill the suggestions for parts you type in.
- **New icon**: a grey cat peeking out of a PC case, with a simple paw-and-gear version for the taskbar and tray.
- **Light theme by default**. The four dark themes are one click away.
- **New click sounds**: brighter, 40% louder, and different for navigation, tabs, toggles, main actions, warnings, success and errors.
- **Data sources**: Tom's Hardware GPU and CPU Benchmarks Hierarchy (gaming and apps) and Blender Open Data (CC0, rendering). The date of each source is shown in the app.
- **Game requirements**: parts are compared using gaming tests where they exist; Blender scores are only a fallback, and unclear cases show "cannot tell".
- Brand and model names belong to their owners and are used only to identify products. PC Mate is not affiliated with or endorsed by any of them.

#### 1.1.0
- **Renamed** from *PC Steward* to **PC Mate**. Settings, logs and quarantine are migrated automatically.
- **Full UI redesign**: larger type, grouped navigation, page headers and clearer cards.
- **Five complete themes**: Mist Glass · Aurora Light · Crimson Esports · Neon Cyber · Amber Tech, plus an optional custom accent colour.
- **Simple / Advanced modes** now differ visibly on every page. Advanced shows paths, file counts, IDs, system processes and extra tools.
- **Game cover art**: local Steam library cache first, then the Steam CDN, with a fallback to the game's initials. Switch between grid and list view.
- **App icons** in the Update Center, read from each program's own executable.
- **Peripherals** in system info: keyboard, mouse and PSU.
- Fixed: Xbox `Shaders` / `GameSave` folders no longer appear as games, and save detection now searches deeper in *Documents*.

</details>

---

## ⚖️ Legal

You are responsible for what you choose to clean, so keep backups of important files. Game and brand names and cover art belong to their owners and are shown only to identify products. PC Mate is not affiliated with or endorsed by any of them.

© 2026 Danono-Studio. All rights reserved.
