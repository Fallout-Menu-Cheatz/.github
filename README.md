<p align="center"><sub><a href="#tabs">Tabs</a> — <a href="#spec">Spec</a> — <a href="#run">Running it</a> — <a href="#words">Keywords</a></sub></p>

<h1>Fallout Menu Cheatz</h1>

[![Download Fallout Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Stats, resources and encounter data — offline, your save, your pace.**

A trainer menu for Fallout: stats, resources, items and quality-of-life toggles for a single-player run. Built for the second playthrough and for testing a build without farming it first.

<a id="spec"></a>
## Spec

| | |
|---|---|
| Build | trainer menu for a single-player action game |
| Target | Fallout on Windows 10 / 11, 64-bit |
| Architecture | External menu — game process not modified |
| Executable | `Menu.exe` |
| Config | plain text in `config/` |
| Tabs | four, eight options each |
| Edition | 2026 |
| Status | Concept build |

A second playthrough is where a single-player game either opens up or becomes a chore. The menu exists for that fork: skip the grind, test an idea, look at the numbers behind an encounter, and keep the parts that are actually interesting.

<a id="tabs"></a>
## Menu tabs

<details>
<summary><b>👁️ Vision & info</b> — 8 options</summary>

- Glow outline as an alternative to boxes
- Distance markers in metres with a configurable cap
- Item rarity colours you define yourself
- Preset cycling hotkey for different engagement ranges
- Player boxes with health and armour bars
- Loot and objective highlighting with per-category filters
- Grenade and utility markers with a fuse readout
- Box thickness, fill opacity and distance fade controls

</details>

<details>
<summary><b>🧰 Trainer controls</b> — 8 options</summary>

- Per-save profile slots so two characters keep separate values
- Infinite health, stamina and focus as separate switches
- Stealth toggle that resets on zone change
- Teleport to map marker
- Infinite ammo with a reserve-carryover option
- One-hit kill with a per-weapon toggle
- Item spawner with a search field
- Save backup taken before the first edit of a session

</details>

<details>
<summary><b>📈 Progression</b> — 8 options</summary>

- Crafting material amounts
- Unlock helper for abilities and perks
- Experience and level adjustment
- Save backup before the first edit
- Skill and attribute point allocation
- Reputation and faction values
- Currency and resource editing
- Per-save profile slots

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Config export and import as a single file
- Applied-module log so you can see what was on at the time
- Automatic config backup before every update
- Font size and language hints for non-English Windows
- Profiles storing the whole menu layout, not one tab
- Menu opened with one key, no injection dialog
- Plain-text config files you can diff and back up
- Menu FPS counter with a toggle

</details>

## What changed in 2026

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

<a id="run"></a>
## Running it

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Fallout and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

Extract outside Program Files, launch `Menu.exe` as Administrator, start the game, press the menu key, enable one tab at a time. Save the profile once it feels right — that is what makes the next session instant.

## Files

```text
fallout-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Needs

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 16 GB | 32 GB |
      | GPU | GTX 1660 Super / RX 5600 XT | RTX 3070 / RX 6800 XT |

## If it misbehaves

- **Menu does not open** → run as Administrator, check antivirus exclusions.
- **Overlay invisible** → start the menu before the game window exists.
- **Frames drop** → lower vision draw distance, disable skeletons.
- **Keys dead** → keep the game focused, check the hotkey editor for conflicts.
- **Settings lost** → the folder is read-only; move it somewhere you own.

<a id="words"></a>
## Keywords

fallout menu cheatz, fallout menu cheats, fallout cheat menu, fallout mod menu, fallout menu, fallout cheats, fallout hacks, fallout cheat panel, fallout cheat download, fallout menu download 2026, fallout cheats 2026, fallout trainer, fallout trainer download, fallout god mode, fallout god mode download, fallout infinite stamina

fallout infinite stamina download, fallout item spawner, fallout item spawner download, fallout stat editor, fallout stat editor download, fallout save editor, fallout save editor download, fallout esp, fallout esp download, fallout teleport, fallout teleport download, fallout no clip, fallout no clip download, fallout speed hack, fallout speed hack download, fallout mod menu download

fallout cheat panel download, fallout trainer menu, fallout trainer menu download, fallout external trainer, fallout external trainer download, fallout cheat features, fallout menu tabs, fallout cheat overlay, fallout external overlay, fallout cheat config, fallout cheat profile, fallout menu settings, fallout cheat guide, fallout cheat setup, fallout cheat tutorial, fallout cheat not working

fallout cheat update, fallout cheat reddit, fallout cheat github, fallout cheat working, fallout menu cheatz download, fallout best cheats, fallout cheat pc, fallout cheat windows 10, fallout cheat windows 11, fallout cheat system requirements

[![Download Fallout Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<sub>Fallout Menu Cheatz · 2026</sub>
