# Dokapon Kingdom Studio (`dkcs_studio`)

> **Dokapon Kingdom Connect Steam Studio** — Modern dark-themed companion, read-only Tactical ESP radar, local frame pacer, and offline sandbox trainer for **Dokapon Kingdom: Connect** on PC (Steam).

[![Release](https://img.shields.io/badge/Release-v1.1.0-6366f1?style=for-the-badge)](https://github.com/muhammadalwansyah/dkcs_studio/releases/tag/v1.1.0)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0ea5e9?style=for-the-badge)](https://github.com/muhammadalwansyah/dkcs_studio/releases/latest)
[![Steam Build](https://img.shields.io/badge/Steam%20Build-12271579-22c55e?style=for-the-badge)](#supported-game-version--safety-gate)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-0%2F54%20%C2%B7%200%2F65%20Clean-22c55e?style=for-the-badge)](#virustotal-security-report-0--54-exe--0--65-zip-clean)
[![Support](https://img.shields.io/badge/Support-SociaBuzz%20Tribe-ec4899?style=for-the-badge)](https://sociabuzz.com/t77ghoib/tribe)

> [!IMPORTANT]
> **Development, Research & Offline Sandbox Use Only — Non-Affiliation Notice**
>
> **Dokapon Kingdom Studio** is an independent, unofficial fan-made companion and memory-research tool built strictly for **development, research, UI/UX experimentation, and offline single-player sandbox play**.
> It is **NOT affiliated with, endorsed by, sponsored by, or connected to** Dokapon, Sting, Idea Factory International, Compile Heart, Examu, or Valve / Steam in any way. All game trademarks, characters, and assets belong to their respective owners.
>
> **Binary-Only Public Repository:** This GitHub repository publishes **only** the compiled Windows portable release (`Dokapon_Kingdom_Studio_v1.1.0_Portable_x64.zip`), documentation, license, and screenshots. Source code and signing utilities are intentionally withheld from public distribution.

---

## Table of Contents

- [Download & Verify](#download--verify)
- [What's New in v1.1.0](#whats-new-in-v110)
- [Supported Game Version & Safety Gate](#supported-game-version--safety-gate)
- [Usage Flow & Step-by-Step Guide](#usage-flow--step-by-step-guide)
- [Feature Showcase & Screenshots](#feature-showcase--screenshots)
  - [Multiplayer Safe (Anti-Desync)](#multiplayer-safe-anti-desync)
  - [Single Player Only (Sandbox & World Control)](#single-player-only-sandbox--world-control)
  - [System, Activity Logs & Freemium Licensing](#system-activity-logs--freemium-licensing)
- [Freemium Model & Supporter Activation](#freemium-model--supporter-activation)
- [VirusTotal Security Report (0 / 54 EXE · 0 / 65 ZIP Clean)](#virustotal-security-report-0--54-exe--0--65-zip-clean)
- [FAQ & Troubleshooting](#faq--troubleshooting)

---

## Download & Verify

Download the native compiled portable archive exclusively from the official GitHub Releases page below and verify both checksums before launching.

| Artifact | Version | Size | SHA-256 Checksum | Download |
| :--- | :--- | :--- | :--- | :--- |
| `Dokapon_Kingdom_Studio_v1.1.0_Portable_x64.zip` | `v1.1.0` | `25.88 MB` (`27,133,702 bytes`) | `97107182cd614e58687ac9025391bc35a982c4bb8b695568976f00d05040bc95` | [Download v1.1.0 Portable ZIP](https://github.com/muhammadalwansyah/dkcs_studio/releases/download/v1.1.0/Dokapon_Kingdom_Studio_v1.1.0_Portable_x64.zip) |
| `Dokapon_Kingdom_Studio.exe` *(inside extracted folder)* | `v1.1.0` | `21.72 MB` (`22,772,736 bytes`) | `c39b77e5bb49601f3144183dc43b69dca004cbf29501383cd69c90a1eb61360f` | Included inside ZIP |

Verify both hashes cleanly in PowerShell after downloading and extracting:

```powershell
Get-FileHash -Algorithm SHA256 .\Dokapon_Kingdom_Studio_v1.1.0_Portable_x64.zip
Get-FileHash -Algorithm SHA256 .\Dokapon_Kingdom_Studio\Dokapon_Kingdom_Studio.exe
```

Expected SHA-256 outputs:

```text
97107182CD614E58687AC9025391BC35A982C4BB8B695568976F00D05040BC95  (Portable ZIP)
C39B77E5BB49601F3144183DC43B69DCA004CBF29501383CD69C90A1EB61360F  (Dokapon_Kingdom_Studio.exe)
```

---

## What's New in v1.1.0

- **Fixed Wild Monster Override & Crash:** Resolved a crash on follow-up yellow-space encounters when using **Force Selected Monster on Next Wild Encounter**, and fixed live dropdown selection updates so switching **Wild Monster** or **Target Visitor** immediately updates the active override.
- **Fixed Pre-Spin 1–5 Wheel Spinner Override:** Selecting multi-wheel rolls (`2–5` dice / `5x Max (30)`) now arms multi-wheel spins cleanly on your turn without requiring a Multi-Spinner item first, while avoiding interference with CPU turns or board movement.
- **New — Post-Spin Step Changer (After Rolling):** Override remaining movement steps (`0–63` steps plus `Stop Here (0)`, `1`, `3`, `6`, `12`, and `30` quick presets) *after* spinning the dice, with automatic reachable-space map highlight updates.
- **Verified Gameplay Labels & Status Accuracy:** Corrected **Local Items Value**, **Salary Bonus Progress**, and **Robbery Cooldown** fields, split active status switches (**Poison**, **Curse**, **Z Plague**) from verified turn timers, updated **Tactical ESP** 4-Player status badges, and cleaned up the **Sunday Event** dropdown selector.

---

## Supported Game Version & Safety Gate

Dokapon Kingdom Studio targets **Dokapon Kingdom: Connect** (`Steam App ID: 2338140`) and enforces an automatic **Runtime Version Gate** before enabling any memory writes or speedhack hooks:

| Steam Build | Release Date | Executable SHA-256 | Studio Status |
| :--- | :--- | :--- | :--- |
| **Build `12271579`** *(Fixes & Updates Patch)* | `2023-09-28` | `0f6c494aa6818caecaa5e94050370a47b6bef180625097421ae36adca29e1b93` | **Supported & Verified** |
| **Build `12119xxx`** *(Initial Steam Launch)* | `2023-09-07` | Different PE layout | **Blocked** *(prevents memory mismatch crashes)* |
| **Build `20204292`** *(Chinese Language Update)* | `2025-10-21` | Recompiled PE / shifted offsets | **Blocked** *(prevents memory mismatch crashes)* |

### Runtime-Only Memory Policy

- **Zero Disk Modification:** `DkkStm.exe`, `.DAT`, and `.CPK` archives are **never** modified on disk.
- **Clean Runtime Restore:** All hooks, QPC frame pacing, and temporary runtime overrides are allocated in memory only and restored automatically when you click **Reset Overrides** or close Dokapon Kingdom Studio.
- **Strict Multiplayer Guardrail:** Navigation tabs clearly separate **Multiplayer Safe** (read-only ESP + local speedhack/alerts) from **Single Player Only** tools, and an automatic online-lobby banner warns you whenever an active online session is detected.

---

## Usage Flow & Step-by-Step Guide

```mermaid
flowchart LR
    A["1. Launch Game — Steam Build 12271579"] --> B["2. Extract Portable ZIP & Run Studio EXE"]
    B --> C{"Playing Mode?"}
    C -->|"Online / Local MP"| D["Multiplayer Safe — Tactical ESP & Speedhack"]
    C -->|"Solo Sandbox"| E["Single Player Tabs — Stats, Packs, Castles"]
    B --> F["24h Free Evaluation"]
    F -->|"Trial Active"| C
    F -->|"Trial Expired"| G["Copy Device ID — DKS-XXXX-XXXX-XXXX"]
    G --> H["Support Any Amount via SociaBuzz Tribe"]
    H --> I["Paste Supporter Key & Unlock"]
```

### Quick Start Steps

1. **Launch Dokapon Kingdom: Connect** via Steam *(ensure you are on the `2023-09-28` Fixes & Updates patch — Build `12271579`)*.
2. **Extract & Run `Dokapon_Kingdom_Studio.exe`:**
   - Extract `Dokapon_Kingdom_Studio_v1.1.0_Portable_x64.zip` anywhere convenient (keep `Dokapon_Kingdom_Studio.exe` together with the bundled runtime DLLs inside the `Dokapon_Kingdom_Studio` folder).
   - Double-click `Dokapon_Kingdom_Studio.exe` for instant native startup (run as Administrator if Windows restricts process attachment).
3. **Check Header Attachment Status:**
   - The top status bar automatically finds `DkkStm.exe`, verifies the Build `12271579` SHA-256 and runtime signatures, and shows your **Connected** indicator plus active **1-Day Evaluation / Supporter License** badge.
4. **Pick Your Safe Mode:**
   - **Multiplayer Lobby?** Stay inside the **Multiplayer Safe** section (**Tactical ESP** and **Speedhack & Alerts**) so opponents never hit state desyncs.
   - **Offline Solo Sandbox?** Explore **Player, Stats & Jobs**, **Gear & Bag Packs**, **Appearance & 3D Models**, **Events, Dice & Darkling**, and **World, Castles & Battle**.
5. **Finish Cleanly:** Click **Reset Overrides** or simply close Dokapon Kingdom Studio when finished — game binaries remain untouched on disk.

---

## Feature Showcase & Screenshots

### Multiplayer Safe (Anti-Desync)

| Tactical ESP Radar | Local Speedhack & Audio Alerts |
| :---: | :---: |
| ![Tactical ESP](./docs/screenshots/01-tactical-esp.png) | ![Speedhack and Alerts](./docs/screenshots/02-speedhack-alerts.png) |
| **11 Read-Only Radar Modules:** Inspect party resources, turn order, active spinner roll, battle state, hidden chests, town incomes, continent castles, and online lobby status without touching game state. | **Client-Side Pace & Notifications:** Run `0.5x–10x` frame pacing via local QPC timing plus custom turn-start, combat, and Rock-Paper-Scissors audio alerts cleanly without desyncing peers. |

---

### Single Player Only (Sandbox & World Control)

> [!WARNING]
> **Single Player Only:** Modifying stats, items, dice outcomes, towns, or castle ownership during an online multiplayer match will cause state desyncs. Use these pages strictly in offline solo sessions or local testing.

| Player, Stats & Jobs | Gear, Items & Bag Packs |
| :---: | :---: |
| ![Player Stats and Jobs](./docs/screenshots/03-player-stats-jobs.png) | ![Gear and Bag Packs](./docs/screenshots/04-gear-bag-packs.png) |
| Inspect and customize HP, SP, ATK, DEF, MAG, SPD, Level, XP, Pocket Gold, Local Items Value, Job mastery, Salary Bonus Progress, Status flags/timers, and active player slot cleanly using player-friendly labels. | Full 12-slot Field Item & 12-slot Field Magic loadout manager with searchable item pickers, built-in meta presets (Super Spinner, Revival, Deathblock, etc.), and instant one-click bag fills. |

| Custom Favorite Pack Builder | Appearance & 3D Models |
| :---: | :---: |
| ![Custom Favorite Pack Builder](./docs/screenshots/05-pack-editor-dialog.png) | ![Appearance and 3D Models](./docs/screenshots/06-appearance-3d-models.png) |
| Build, save, rename, edit, or delete your own custom **Favorite Item Packs** and **Favorite Field Magic Packs** persisted locally across sessions. | Swap in-game character models, hairstyles, palette colors, battle poses, and NPC/boss visual presets live in your offline sandbox. |

| Events, Dice & Darkling Sandbox | World Map, Towns & Continent Castles |
| :---: | :---: |
| ![Events Dice and Darkling](./docs/screenshots/07-events-dice-darkling.png) | ![World Castles and Towns](./docs/screenshots/08-world-castles-towns.png) |
| Lock 1–5 spinner rolls pre-spin, change remaining steps after rolling via **Post-Spin Step Changer**, or configure Darkling contracts, weekly/turn counters, Chapter progression, and encounter rules cleanly. | Dedicated **Continent Castles (`7` Castles)** manager kept strictly separate from the **Towns (`50` Towns)** editor, with one-click owner reassignment, investment levels, teleporter, and live Wild Monster encounter overrides. |

---

### System, Activity Logs & Freemium Licensing

| Support & License Center |
| :---: |
| ![Support and License Page](./docs/screenshots/09-support-license.png) |
| View remaining evaluation time, copy your hardware-bound **Device ID (`DKS-XXXX-XXXX-XXXX`)**, activate an offline Ed25519 **Supporter Key**, inspect local logs (`%APPDATA%\DokaponKingdomStudio\logs\studio.log`), or deactivate cleanly on this machine. |

---

## Freemium Model & Supporter Activation

Dokapon Kingdom Studio runs out of the box with a **free 24-hour (1-Day) Evaluation Window** so you can test Tactical ESP, Speedhack, Bag Packs, Castle Editor, and every module before deciding to support development.

### How to Support & Get Your Key

1. Open **System -> Support & License** in Dokapon Kingdom Studio and click **Copy ID** next to your Device ID (`DKS-XXXX-XXXX-XXXX`).
2. Visit our official support page on **SociaBuzz Tribe**:
   **[https://sociabuzz.com/t77ghoib/tribe](https://sociabuzz.com/t77ghoib/tribe)** *(any donation amount is appreciated — supports PayPal, Visa/Mastercard, Apple Pay, Google Pay, and local QRIS)*.
3. Paste your **Device ID (`DKS-XXXX-XXXX-XXXX`)** inside your SociaBuzz support message/note so your offline **Ed25519 Supporter Key** is bound securely to your PC.
4. Paste the received key into the **Supporter Key** box inside **Support & License** and click **Activate Key** — activation works completely offline from that point forward.

---

## VirusTotal Security Report (0 / 54 EXE · 0 / 65 ZIP Clean)

**`Dokapon_Kingdom_Studio.exe`** (`v1.1.0`) is compiled natively from source via **Nuitka (`--standalone` + MSVC `cl 14.5`)** with full Windows PE version metadata and **zero** self-extracting packer/onefile stubs — eliminating false positives across all security engines.

| Audited Artifact | Detection Ratio | Status | VirusTotal Report |
| :--- | :---: | :--- | :--- |
| `Dokapon_Kingdom_Studio.exe` | **`0 / 54`** | **100% Clean — No security vendors flagged this file as malicious** | [View EXE Report on VirusTotal](https://www.virustotal.com/gui/file/c39b77e5bb49601f3144183dc43b69dca004cbf29501383cd69c90a1eb61360f) |
| `Dokapon_Kingdom_Studio_v1.1.0_Portable_x64.zip` | **`0 / 65`** | **100% Clean — No security vendors flagged this file as malicious** | [View ZIP Report on VirusTotal](https://www.virustotal.com/gui/file/97107182cd614e58687ac9025391bc35a982c4bb8b695568976f00d05040bc95) |

- **Executable SHA-256:** `c39b77e5bb49601f3144183dc43b69dca004cbf29501383cd69c90a1eb61360f`
- **Portable ZIP SHA-256:** `97107182cd614e58687ac9025391bc35a982c4bb8b695568976f00d05040bc95`

| Compiled Executable Scan (`0 / 54` Clean) | Portable Release ZIP Scan (`0 / 65` Clean) |
| :---: | :---: |
| ![VirusTotal EXE Scan Result](./docs/screenshots/10-virustotal-scan.png) | ![VirusTotal ZIP Scan Result](./docs/screenshots/11-virustotal-zip-scan.png) |

---

## FAQ & Troubleshooting

<details>
<summary><strong>Q: Why does the release come as a portable ZIP folder instead of a packed single-file EXE?</strong></summary>

Packed one-file stubs extract payloads to temporary directories on every launch, which frequently triggers false heuristic alerts (`Wacatac`) in antivirus engines. Compiling natively with **Nuitka `--standalone` (MSVC)** removes the self-extractor stub completely — making startup faster and achieving an audited **`0 / 54` (`0 / 65` ZIP) Clean** score on VirusTotal. Keep the extracted folder together when launching `Dokapon_Kingdom_Studio.exe`.

</details>

<details>
<summary><strong>Q: Why does the tool say my version of DkkStm.exe is blocked or unsupported?</strong></summary>

Dokapon Kingdom Studio strictly targets **Steam Build `12271579` (2023-09-28)**. The earlier Launch build (`2023-09-07`) and the Chinese Update (`Build 20204292`, `2025-10-21`) shifted memory structures and function addresses. Blocking mismatched builds prevents crashes and corrupted save data.

</details>

<details>
<summary><strong>Q: Will this get my Steam account banned or trigger anti-cheat?</strong></summary>

**Dokapon Kingdom: Connect** on Steam has no kernel anti-cheat like VAC or EAC, and the tool never touches game files on disk. However, always keep **Single Player Only** features strictly in offline solo play so other players do not experience turn/inventory desyncs.

</details>

<details>
<summary><strong>Q: Where are custom packs and application logs stored?</strong></summary>

Local configuration, favorite item/magic packs, license state, and rolling logs (`studio.log`) are stored cleanly inside `%APPDATA%\DokaponKingdomStudio\`.

</details>

---

## Support the Project

If Dokapon Kingdom Studio saves you time testing builds, learning game internals, or experimenting in offline sandboxes, consider supporting continued updates via **[SociaBuzz Tribe](https://sociabuzz.com/t77ghoib/tribe)**:

**[https://sociabuzz.com/t77ghoib/tribe](https://sociabuzz.com/t77ghoib/tribe)**

Licensed under the [End-User Binary Distribution & Non-Affiliation License](./LICENSE).
