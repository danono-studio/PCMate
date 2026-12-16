# 🐱 PC Mate

**English** ｜ [繁體中文](#繁體中文) ｜ [简体中文](#简体中文)

A free Windows 10 / 11 assistant for gamers. Rate your Where Winds Meet gear, see what fills your drive, check whether your PC can run a game, and clean up without losing files.

**[⬇️ Download the latest version](https://github.com/danono-studio/PCMate/releases/latest)** · Version 2.1 · 64-bit · Traditional Chinese, Simplified Chinese, English

![Home page](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/en-home.png)

## ✨ What it does

**Where Winds Meet**
- 🐲 **Gear rating**: drop in screenshots of your gear to get a rating, the affixes to replace and an estimated damage gain.
- 🎯 **Gameplay analysis**: prepares a prompt and picture sheets for the AI you already use, then keeps the scores and mistakes.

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
1. Open **[Releases](https://github.com/danono-studio/PCMate/releases/latest)** and download `PCMate_Setup_v2.1_x64.exe`.
2. Run it and follow the steps. No administrator rights are needed to install; you can pick the folder.
3. Open PC Mate from the Start menu. To remove it: Settings → Apps → Installed apps → PC Mate.

**Portable (no install)**
1. Download `PCMate-v2.1-win-x64.zip` from the same page.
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

## 繁體中文

給玩家用的免費 Windows 10 / 11 電腦小幫手。算燕雲十六聲的裝備畢業率、看 C 槽被誰吃掉、查電腦跑不跑得動遊戲，清理也不怕刪錯。

**[⬇️ 下載最新版](https://github.com/danono-studio/PCMate/releases/latest)**・版本 2.1・64 位元・繁體中文、簡體中文、英文

![首頁](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/zh-tw-home.png)

### ✨ 能做什麼

**燕雲十六聲**
- 🐲 **裝備畢業率**：拉進裝備截圖，就會算出畢業率、該換的詞條，還會估算傷害差多少。
- 🎯 **打法分析**：幫你準備好提示詞和畫面，交給你自己的 AI，再把評分和失誤記下來。

**玩遊戲**
- 🎮 **我的遊戲**：Steam、Epic、Xbox、GOG、EA、Ubisoft、Battle.net 的大小、封面和存檔位置。
- 🖥️ **遊戲跑得動嗎**：拿遊戲需求跟你的電腦比。
- ⚡ **遊戲前準備**：關掉你勾選的背景程式，玩完再幫你打開。

**保養電腦**
- 💽 **C 槽被誰吃掉**：用圖看最大的資料夾，並用白話說明那是什麼。
- 📅 **每週報告**：看這週多了什麼。
- 🧹 **清理垃圾**：只先勾安全的項目，檔案會放進資源回收筒。
- 🎬 **影片整理**：找出佔空間的遊戲錄影和其他影片。
- 🔧 **電腦配備**：零件、跑分、效能排行、升級試算和台灣價格走勢。
- 🔄 **軟體更新、記憶體、開機程式、網路測速和 RGB 燈光。**

| 裝備畢業率 | C 槽被誰吃掉 | 電腦配備 |
|---|---|---|
| ![裝備畢業率](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/zh-tw-gear.png) | ![C 槽](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/zh-tw-space.png) | ![電腦配備](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/zh-tw-hardware.png) |

<sub>截圖內容為示意資料。</sub>

### 📥 怎麼安裝

**安裝版（推薦）**
1. 打開 **[Releases](https://github.com/danono-studio/PCMate/releases/latest)**，下載 `PCMate_Setup_v2.1_x64.exe`。
2. 執行後照畫面指示安裝，不需要系統管理員權限，也可以自己選安裝位置。
3. 從開始功能表打開 PC Mate。要移除時：設定 → 應用程式 → 已安裝的應用程式 → PC Mate。

**免安裝版**
1. 在同一頁下載 `PCMate-v2.1-win-x64.zip`。
2. 在 zip 上按右鍵，選「解壓縮全部」。不要直接在壓縮檔裡執行。
3. 打開資料夾，執行 `PCMate.exe`。

兩種都會自動更新，設定也是共用的。

**出現「Windows 已保護您的電腦」？** PC Mate 還沒有買程式碼簽章，所以 Windows 不認識它。按「其他資訊」，再按「仍要執行」。想先確認檔案沒被改過，可以跟同資料夾的 `SHA256.txt` 比對：

```powershell
Get-FileHash .\PCMate.exe -Algorithm SHA256
```

需要 Windows 10（2004 版以上）或 Windows 11，以及 Microsoft Edge WebView2，大部分電腦都已經有了。

### ❓ 常見問題

**要錢嗎？** 不用，全部功能免費。想支持作者可以[點這裡贊助](https://ko-fi.com/danonostudio)，信用卡、Apple Pay、Google Pay（看裝置）和 PayPal 都可以。連結會打開 Ko-fi，這是讓大家贊助創作者的網站。

**會刪掉我的檔案嗎？** 清掉的檔案會放進資源回收筒，清空之前都救得回來。遊戲存檔受到保護。

**會收集資料嗎？** 不會。截圖和報告只留在你的電腦。只有檢查更新、讀 Steam 遊戲頁、查價格、測速，以及打開你點的連結時才會連網。

**為什麼一定要更新？** 遊戲資料和修正要更新後才有。每次下載都會先核對 SHA-256 才安裝。沒網路時照常能用。

**畢業率和傷害估算是官方的嗎？** 不是。資料來自玩家網站和玩家實測，適合打 BOSS 時參考。論劍的資料還在收集。

**會自動裝驅動或 BIOS 嗎？** 不會，只給官方網站的連結。

**有公開原始碼嗎？** 沒有，這裡只放程式和說明。

**遇到問題？** 按程式裡的「意見回饋」，或到 [GitHub Issues](https://github.com/danono-studio/PCMate/issues) 留言。

### 🆕 更新紀錄

- **2.1**：鳴金·霆兩把槍不再互相蓋掉、流派和大外／小外改成大按鈕、武器格子標出武器種類。
- **2.0**：安裝版（Setup.exe），免安裝版繼續提供。水墨風分享卡和 QR Code、AI 生圖提示詞、小外流和雙切畢業率、新裝備比較、AI 匯入英文和越南文名稱。
- **1.9.9**：開啟時先更新、換詞條傷害估算、招式名稱到 2.5 版、零件價格走勢、每週報告、資料夾白話說明、每頁都有說明。
- **1.9.8**：新增贊助按鈕。搬到 danono-studio/PCMate，v1.9.7 以前的版本需要手動下載一次。
- **1.9.7**：聖誕造型、下雪和音樂盒，遊戲錄影有縮圖。
- **1.9.6**：下載太慢時可以改從網頁更新，更新說明會用你的語言。
- **1.9.5**：遊戲錄影整理、自動使用 Windows 的語言、新功能視窗。
- **1.9.4**：C 槽空間地圖、遊戲前準備、硬碟健康提醒。
- **1.9.3**：修正主題面板被切掉、文字太淡。
- **1.9.2**：白色和深色毛玻璃外觀，關閉程式更安全，設定更不容易壞。
- **1.9.1**：每頁可以切換列表或格子，回收筒可以全選。
- **1.9.0**：清掉的檔案改放資源回收筒，找得到官方啟動器的燕雲十六聲，新增意見回饋。

1.8.0 以前的紀錄在上面的英文區塊。

---

## 简体中文

给玩家用的免费 Windows 10 / 11 电脑小帮手。算燕云十六声的装备毕业率、看 C 盘被谁吃掉、查电脑跑不跑得动游戏，清理也不怕删错。

**[⬇️ 下载最新版](https://github.com/danono-studio/PCMate/releases/latest)**・版本 2.1・64 位・繁体中文、简体中文、英文

![首页](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/zh-cn-home.png)

### ✨ 能做什么

**燕云十六声**
- 🐲 **装备毕业率**：拉进装备截图，就会算出毕业率、该换的词条，还会估算伤害差多少。
- 🎯 **打法分析**：帮你准备好提示词和画面，交给你自己的 AI，再把评分和失误记下来。

**玩游戏**
- 🎮 **我的游戏**：Steam、Epic、Xbox、GOG、EA、Ubisoft、Battle.net 的大小、封面和存档位置。
- 🖥️ **游戏跑得动吗**：拿游戏需求跟你的电脑比。
- ⚡ **游戏前准备**：关掉你勾选的后台程序，玩完再帮你打开。

**保养电脑**
- 💽 **C 盘被谁吃掉**：用图看最大的文件夹，并用白话说明那是什么。
- 📅 **每周报告**：看这周多了什么。
- 🧹 **清理垃圾**：只先勾安全的项目，文件会放进回收站。
- 🎬 **视频整理**：找出占空间的游戏录像和其他视频。
- 🔧 **电脑配置**：零件、跑分、性能排行、升级试算和台湾价格走势。
- 🔄 **软件更新、内存、开机启动项、网络测速和 RGB 灯光。**

| 装备毕业率 | C 盘被谁吃掉 | 电脑配置 |
|---|---|---|
| ![装备毕业率](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/zh-cn-gear.png) | ![C 盘](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/zh-cn-space.png) | ![电脑配置](https://raw.githubusercontent.com/danono-studio/PCMate/main/docs/zh-cn-hardware.png) |

<sub>截图内容为示意数据。</sub>

### 📥 怎么安装

**安装版（推荐）**
1. 打开 **[Releases](https://github.com/danono-studio/PCMate/releases/latest)**，下载 `PCMate_Setup_v2.1_x64.exe`。
2. 运行后照画面指示安装，不需要管理员权限，也可以自己选安装位置。
3. 从开始功能表打开 PC Mate。要移除时：设置 → 应用程序 → 安装的应用 → PC Mate。

**免安装版**
1. 在同一页下载 `PCMate-v2.1-win-x64.zip`。
2. 在 zip 上按右键，选「全部解压缩」。不要直接在压缩文件里运行。
3. 打开文件夹，运行 `PCMate.exe`。

两种都会自动更新，设置也是共用的。

**出现「Windows 已保护您的电脑」？** PC Mate 还没有买代码签名，所以 Windows 不认识它。按「其他信息」，再按「仍要运行」。想先确认文件没被改过，可以跟同文件夹的 `SHA256.txt` 比对：

```powershell
Get-FileHash .\PCMate.exe -Algorithm SHA256
```

需要 Windows 10（2004 版以上）或 Windows 11，以及 Microsoft Edge WebView2，大部分电脑都已经有了。

### ❓ 常见问题

**要钱吗？** 不用，全部功能免费。想支持作者可以[点这里赞助](https://ko-fi.com/danonostudio)，信用卡、Apple Pay、Google Pay（看设备）和 PayPal 都可以。链接会打开 Ko-fi，这是让大家赞助创作者的网站。

**会删掉我的文件吗？** 清掉的文件会放进回收站，清空之前都救得回来。游戏存档受到保护。

**会收集数据吗？** 不会。截图和报告只留在你的电脑。只有检查更新、读 Steam 游戏页、查价格、测速，以及打开你点的链接时才会联网。

**为什么一定要更新？** 游戏数据和修正要更新后才有。每次下载都会先核对 SHA-256 才安装。没网络时照常能用。

**毕业率和伤害估算是官方的吗？** 不是。数据来自玩家网站和玩家实测，适合打 Boss 时参考。论剑的数据还在收集。

**会自动装驱动或 BIOS 吗？** 不会，只给官方网站的链接。

**有公开源代码吗？** 没有，这里只放程序和说明。

**遇到问题？** 按程序里的「意见反馈」，或到 [GitHub Issues](https://github.com/danono-studio/PCMate/issues) 留言。

### 🆕 更新记录

- **2.1**：鸣金·霆两把枪不再互相盖掉、流派和大外／小外改成大按钮、武器格子标出武器种类。
- **2.0**：安装版（Setup.exe），免安装版继续提供。水墨风分享卡和 QR Code、AI 生图提示词、小外流和双切毕业率、新装备比较、AI 导入英文和越南文名称。
- **1.9.9**：打开时先更新、换词条伤害估算、招式名称到 2.5 版、零件价格走势、每周报告、文件夹白话说明、每页都有说明。
- **1.9.8**：添加赞助按钮。搬到 danono-studio/PCMate，v1.9.7 以前的版本需要手动下载一次。
- **1.9.7**：圣诞造型、下雪和音乐盒，游戏录像有缩略图。
- **1.9.6**：下载太慢时可以改从网页更新，更新说明会用你的语言。
- **1.9.5**：游戏录像整理、自动使用 Windows 的语言、新功能窗口。
- **1.9.4**：C 盘空间地图、游戏前准备、硬盘健康提醒。
- **1.9.3**：修正主题面板被切掉、文本太淡。
- **1.9.2**：白色和深色毛玻璃外观，关闭程序更安全，设置更不容易坏。
- **1.9.1**：每页可以切换列表或格子，回收站可以全选。
- **1.9.0**：清掉的文件改放回收站，找得到官方启动器的燕云十六声，添加意见反馈。

1.8.0 以前的记录在上面的英文区块。

---

## ⚖️ Legal

You are responsible for what you choose to clean, so keep backups of important files. Game and brand names and cover art belong to their owners and are shown only to identify products. PC Mate is not affiliated with or endorsed by any of them.

© 2026 Danono-Studio. All rights reserved.
