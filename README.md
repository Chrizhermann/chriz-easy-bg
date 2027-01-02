# Chriz Easy BG (CEBG)

A one-click Windows installer and launcher for ChrizFader's curated **Baldur's Gate: Enhanced
Edition + Siege of Dragonspear + Baldur's Gate II: Enhanced Edition** playthrough joined via
**EET** (**501 default components across 75 install runs and 59 mods** in app `v0.1.42` /
collection `0.1.36`).

- **Player Guide & Mod List:** **[bg.chrizfader.org/collection](https://bg.chrizfader.org/collection)**
- **Rules & Balance Changes:** **[bg.chrizfader.org/rules](https://bg.chrizfader.org/rules)**
- **Download Installer:** **[Latest Release](https://github.com/Chrizhermann/chriz-easy-bg/releases/latest)**
- **Want a lighter setup?** Under **Starting setup**, choose **Quality of life only**. You get the EE Fixpack, selected fixes, EEex, BuffBot, inventory search, Store All and rotating saves. SCS and combat overhauls stay off. Select **Customize** to change the choices. Use **Show all mods** to see the full list.
- **Already playing?** Update the launcher and keep your current game and saves. To play the lighter setup, create a separate installation and start a fresh game there. With collection 0.1.36 you can also [import the choices file](https://github.com/Chrizhermann/chriz-easy-bg/releases/download/v0.1.42/Chriz-Easy-BG-Quality-of-Life-0.1.36.json) under **Customize > Import choices**. In 0.1.41, turn off **Fast Traps** in EEex Options for normal detection timing.
- **Already playing with the early party XP boost (695)?** Close the game, update the launcher and select your game in **Updates**. Choose **Check for a SoA party XP update**, then **Update SoA party XP**. Continue your current save. The bonus applies to future shared awards in Shadows of Amn. Each extra living member adds 70% below 500,000 XP per character and 35% up to 1,250,000 XP. **Undo** restores the previous script. Earned XP stays in your save.
- **Existing BG installations with Modpack alpha.40 and Campaign XP Caps** can use the [separate dual-class level-up update](https://github.com/Chrizhermann/chriz-bg-modpack/releases/tag/v0.2.0-alpha.41). Updating the app alone leaves installed game files unchanged.

---

## Part 1: For Players

<p align="center">
  <img src="docs/images/cebg-install.png" alt="Chriz Easy BG Candlekeep theme install screen" width="49%" />
  <img src="docs/images/cebg-customize.png" alt="Chriz Easy BG Candlekeep theme Customize screen" width="49%" />
</p>

Chriz Easy BG copies your own clean trilogy games into a separate destination folder, downloads
and verifies every mod from its official source, installs them in tested order, and serves as a
clean launcher afterward. Your original games and saves are never modified.

### What You Need

- **64-bit Windows 10 or 11** and an active internet connection during installation.
- **Your own clean `2.7.3.0` installations** of **Baldur's Gate: Enhanced Edition + Siege of
  Dragonspear** and **Baldur's Gate II: Enhanced Edition**:
  - English Steam `2.7.3.0` is tested;
  - GOG (`BaldurII.exe` handled automatically), Beamdog, and other usable Windows copies install
    as **Less tested** with a notice; mods install in English.
- **About 62 GB of free disk space** (preflight upper-bound estimate covering copied game files,
  ~9–10 GB of download/unpack cache, and safety margin). Installs onto **NTFS, exFAT, and FAT32**
  drives.

### Quick Install Guide

1. **Download and open CEBG** from [bg.chrizfader.org/collection](https://bg.chrizfader.org/collection)
   or [Latest Release](https://github.com/Chrizhermann/chriz-easy-bg/releases/latest). Close the
   games and any save editors first.
2. **Confirm game sources & destination:** Check the detected BG:EE + SoD and BG2:EE folders (or
   use **Change source**), enter an **Install name**, and choose a new, empty **Install location**
   outside your Steam/GOG folders.
3. **Pick a starting setup.** Keep **Full curated setup** for the stream experience, or choose
   **Quality of life only** for fixes and convenience tools. Both support **Customize**.
   In the lighter setup, press **F11** for BuffBot and **Ctrl+F** for inventory search.
4. **Click Install Chriz Easy BG:** Keep your PC awake. Download or skip **Evandra** when prompted,
   and use **Pause after current mod** anytime to resume later from **My installs**.
5. **Click Play Chriz Easy BG:** Optionally enable **Start Radar with the game** to run **BG Radar
   Overlay** alongside play. The modded copy keeps its own isolated profile in Documents so saves
   and portraits stay separate.

### Installation help

- If **EET import** stopped while accessing the Trilogy folder in Documents, update the app and retry the failed step. EET now uses its own setup folder. The finished game still uses its private save profile in Documents.
- For **external drives**, open **My installs** and choose **Delete / remove installation…**. For a disconnected drive, **Remove from list** keeps your files and saves. To delete the installation folder, reconnect the drive first and check the path before confirming.
- Save **diagnostics** as a ZIP in Downloads or another writable folder outside the campaign. Review the contents before sharing.
- Easy BG installs SoD Remix in English. The [standalone mod](https://github.com/Chrizhermann/chriz-sod-rebalance/releases/tag/v0.6.22) also offers Simplified Chinese.

### Full curated setup highlights

- **One seamless saga (BG1 → SoD → SoA → ToB):** Joins the full trilogy with **EET**, **SoD Remix** (`v0.6.22`: direct Ducal Palace opening, silent lump-sum XP, post-War-Council Korlasz,
  engine-native pre-SoD 3-choice Skip menu, early BG1 companions, revamped Bridgefort, Boareskyr
  Bridge, clean stone Avernus one-way portal with confirmation dialog, and dormant-safe live-toggleable Insane bridge sequencers `257`), and **Ascension** for Throne of Bhaal.
- **Smarter tactical combat & balance:** **Sword Coast Stratagems**, **Spell Revisions**, **BG
  Rebalance** (`v0.8.23`: *Choose Your Run* on the default, LeUI, Infinity UI++ and Dragonspear UI++ start screens, automatic difficulty confirmation, Run Certificates, crash-safe Ironman
  backup journal, True Time Stop, Round Clock, Ducal Palace Coronation hostility & Confusion fix,
  fairer spells and items, AoE ranged on-hit fix, Apex Dragons, and dormant-safe live-toggleable
  Challenge Mode rules), **Rogue Rebalancing**, **IWDification** spells, and
  **Chriz BG Modpack** (`v0.2.0-alpha.44`: companion continuity, Rasaad BG1 ambush guard, reader-level scroll
  casting, Fast Traps, BG1 and Shadows of Amn early party XP boost, instant Watcher's Keep teleporters, fixes, and
  dormant-safe live-toggleable `235` / `652` / `680` Challenge Mode rules).
- **Kits, companions & randomized loot:** **The Artisan's Kitpack**, **Bardic Wonders**,
  companions (**Evandra**, **Fade**, **Pai'Na**, **Sarah**, **Safana in Amn**, **Sirene**,
  **Xan**, **Yeslick**), **18 custom player voicepacks**, and **Chriz Item Randomiser** (`v1.1.2`:
  default-ON Main Choice switch, automatic post-install default setup that disables cursed-item
  disguises when *Hide Unidentified Item Appearance* is selected, and a **Configure Item Randomiser**
  button on the launcher home screen).
- **Quality of life & visuals:** **EEex** (Left-Shift spell overview, empty-container shading,
  cooldown timers, LuaJIT), **In-game Quality of Life** (`Options -> EEex -> Quality of Life`: live Out-of-Combat Movement & Casting Speed, Fast Trap Detection, and Unpaused Inventory toggles — also patchable onto existing installs via **Updates -> In-game Quality of Life**), **Container QoL** (`Store All`, auto-identify, direct scroll scribing & potion use inside bags), **Store & Fence** (6-tier immersive word readout + live *Show Exact Steal Numbers* toggle), optional **Once-per-spell scribing XP** (Challenge Mode), **BuffBot** (`F11`, `v1.19.0`: party buff automation with scrolls, wands and familiar targets, temporary
  *Auto-Pause: Spell Cast* suppression during buff runs, and multiplayer guest preset persistence),
  **Bubb's Spell Menu Extended**, **Chriz Overhead Text**, **Chriz Multiplayer Fix**
  (lobby crash fix and Load-screen save copy), **Chriz Object Pool** (eliminates the 32,768-object
  session crash in long runs), **Chriz Summon Formations** (`v0.1.0`: smart Vanguard & Protective Ring summon positioning), **Baldur's Gate Graphical Overhaul**, **Hidden Gameplay Options**,
  **The Tweaks Anthology**, and **high-FPS frame pacing** (automatic Infinity UI++ HUD frame
  throttle, zero idle background scans, and `EEex Options` crash/translation fixes).

### App Features

- **Verified downloads & resilient install flow:** Checks every archive against its pinned SHA-256
  hash and guides you cleanly through changed downloads or individual component prompts without
  throwing away finished steps.
- **Pause & resume:** **Pause after current mod** stops cleanly between mods so you can continue
  later from **My installs**.
- **Saved mod choices (Export, Import & 1-click Copy):** Inside **Customize → Saved mod choices**, copy all choices and manual-mod pauses from an existing installation in one click, or export/import a portable JSON file (zero local paths; untouched options adopt newer defaults automatically). Existing installs also offer **Export mod choices…** inside the collapsed **Installed mods** drawer.
- **In-app Updates & BuffBot updates:** **Updates → Update CEBG app** updates the installer without
  touching your games; **Updates → BuffBot** updates BuffBot in place with a backup and **Undo**;
  **Create updated installation** builds a fresh folder when a new collection ships (preserving
  running playthroughs without unsafe full-stack surgery).
- **Feedback & Diagnostics:** **Feedback**, **Report this problem**, and **Export diagnostics**
  (with Windows user and PC names redacted) prepare clean reports for GitHub or Discord.

---

## Part 2: Limitations, Source & License

### Known Limitations & Verification

- **Windows unknown-publisher prompt:** Installer packages carry a signed Tauri/Minisign updater
  signature, not a Windows Authenticode publisher certificate, so Windows SmartScreen may warn
  about an unknown publisher. Download only from **[bg.chrizfader.org/collection](https://bg.chrizfader.org/collection)**
  or this repository's **[Releases](https://github.com/Chrizhermann/chriz-easy-bg/releases)** and
  verify the `SHA256SUMS` digest:
  ```powershell
  Get-FileHash .\Chriz.Easy.BG_0.1.42_x64-setup.exe -Algorithm SHA256
  ```
  (`c32f89f01591a2d682517e711a3246965b31482ee514de8af8dd8b30cad425f2` for `v0.1.42`)
- **Testing scope:** Only English Steam `2.7.3.0` is fully tested; optional **Customize**
  combinations and manual-mod pauses cannot all be playtested individually.
- **Evandra manual download:** **Evandra** must be downloaded manually from its official
  Gibberlings3 page when prompted (or skipped before installation).

### Help, Discord & Issue Reports

- **Player Guide & Troubleshooting:** [bg.chrizfader.org/collection](https://bg.chrizfader.org/collection) ·
  [Troubleshooting & Backup Guide](https://github.com/Chrizhermann/chriz-bg-collection/blob/main/docs/troubleshooting.md)
- **Community & Bug Reports:** [ChrizFader's Discord](https://discord.gg/RtXjRzy68k) or
  [GitHub Issues](https://github.com/Chrizhermann/chriz-easy-bg/issues). Export diagnostics in the
  app first and check logs for any personal details before sharing.

### Source Code & Mod Credits

- **Source Repository:** CEBG's installer UI, Rust engine, and recipes are open source in
  [`Chrizhermann/chriz-bg-collection`](https://github.com/Chrizhermann/chriz-bg-collection) — see
  the [Windows build guide](https://github.com/Chrizhermann/chriz-bg-collection/blob/main/docs/BUILDING.md).
  This repository hosts official releases, the `alpha` updater feed, and player documentation.
- **Mod Credits:** Credit for all included mods belongs to their original authors. View the full
  curated mod list and live install order at **[bg.chrizfader.org/collection](https://bg.chrizfader.org/collection)**
  and **[bg.chrizfader.org/weidulog](https://bg.chrizfader.org/weidulog)**, plus the
  `component-inventory.json` attached to each release.

### License

The documentation and files in this repository — as well as CEBG's own installer, engine, and
recipe tooling in [`chriz-bg-collection`](https://github.com/Chrizhermann/chriz-bg-collection) —
are licensed under the **MIT License** (see [LICENSE](LICENSE)).

Third-party mods retain their original authors' rights and licenses and are **not** redistributed
by CEBG. Bundled software and font dependencies retain their respective terms; see
[`THIRD_PARTY_NOTICES.md`](https://github.com/Chrizhermann/chriz-bg-collection/blob/main/THIRD_PARTY_NOTICES.md).
