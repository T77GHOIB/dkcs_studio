# Dokapon Kingdom Studio (`dkcs_studio`)

> **Dokapon Kingdom Connect Steam Studio** — Modern dark-themed companion, read-only Tactical ESP radar, local frame pacer, and offline sandbox trainer for **Dokapon Kingdom: Connect** on PC (Steam).

[![Release](https://img.shields.io/badge/Release-v1.0.0-6366f1?style=for-the-badge)](https://github.com/muhammadalwansyah/dkcs_studio/releases/tag/v1.0.0)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0ea5e9?style=for-the-badge)](https://github.com/muhammadalwansyah/dkcs_studio/releases/latest)
[![Steam Build](https://img.shields.io/badge/Steam%20Build-12271579-22c55e?style=for-the-badge)](#supported-game-version--safety-gate)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-63%2F68%20Clean%20%285%2F68%20Heuristic%29-f59e0b?style=for-the-badge)](#virustotal-security-report)
[![Support](https://img.shields.io/badge/Support-SociaBuzz%20Tribe-ec4899?style=for-the-badge)](https://sociabuzz.com/t77ghoib/tribe)

> [!IMPORTANT]
> **Development, Research & Offline Sandbox Use Only — Non-Affiliation Notice**
>
> **Dokapon Kingdom Studio** is an independent, unofficial fan-made companion and memory-research tool built strictly for **development, research, UI/UX experimentation, and offline single-player sandbox play**.
> It is **NOT affiliated with, endorsed by, sponsored by, or connected to** Dokapon, Sting, Idea Factory International, Compile Heart, Examu, or Valve / Steam in any way. All game trademarks, characters, and assets belong to their respective owners.
>
> **Binary-Only Public Repository:** This GitHub repository publishes **only** the compiled Windows release (`Dokapon_Kingdom_Studio.exe`), documentation, license, and screenshots. Source code and signing utilities are intentionally withheld from public distribution.

---

## Table of Contents

- [Download & Verify](#download--verify)
- [Supported Game Version & Safety Gate](#supported-game-version--safety-gate)
- [Usage Flow & Step-by-Step Guide](#usage-flow--step-by-step-guide)
- [Feature Showcase & Screenshots](#feature-showcase--screenshots)
  - [Multiplayer Safe (Anti-Desync)](#multiplayer-safe-anti-desync)
  - [Single Player Only (Sandbox & World Control)](#single-player-only-sandbox--world-control)
  - [System, Activity Logs & Freemium Licensing](#system-activity-logs--freemium-licensing)
- [Freemium Model & Supporter Activation](#freemium-model--supporter-activation)
- [VirusTotal Security Report](#virustotal-security-report)
- [FAQ & Troubleshooting](#faq--troubleshooting)

---

## Download & Verify

Download the compiled executable exclusively from the official GitHub Releases page below and verify its cryptographic hash before launching.

| Artifact | Version | Size | SHA-256 Checksum | Download |
| :--- | :--- | :--- | :--- | :--- |
| `Dokapon_Kingdom_Studio.exe` | `v1.0.0` | `23.27 MB` (`24,400,852 bytes`) | `a326c4a8faed4f4b600d0231bd80e7fd2c2635efdf5b52152138d135fc045792` | [Download v1.0.0 EXE](https://github.com/muhammadalwansyah/dkcs_studio/releases/download/v1.0.0/Dokapon_Kingdom_Studio.exe) |

Verify the SHA-256 hash in PowerShell after downloading:

```powershell
Get-FileHash -Algorithm SHA256 .\Dokapon_Kingdom_Studio.exe
```

Make sure the output matches:

```text
A326C4A8FAED4F4B600D0231BD80E7FD2C2635EFDF5B52152138D135FC045792
```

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
    A["1. Launch Game — Steam Build 12271579"] --> B["2. Run Studio EXE — Auto Verify"]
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
2. **Download & Run `Dokapon_Kingdom_Studio.exe`** (no Python or extra installer required; run as Administrator if Windows restricts process attachment).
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
| Inspect and customize HP, SP, ATK, DEF, MAG, SPD, Level, XP, Gold, Bank savings, Job level mastery, Status ailments, and active player slot cleanly using player-friendly labels. | Full 12-slot Field Item & 12-slot Field Magic loadout manager with searchable item pickers, built-in meta presets (Super Spinner, Revival, Deathblock, etc.), and instant one-click bag fills. |

| Custom Favorite Pack Builder | Appearance & 3D Models |
| :---: | :---: |
| ![Custom Favorite Pack Builder](./docs/screenshots/05-pack-editor-dialog.png) | ![Appearance and 3D Models](./docs/screenshots/06-appearance-3d-models.png) |
| Build, save, rename, edit, or delete your own custom **Favorite Item Packs** and **Favorite Field Magic Packs** persisted locally across sessions. | Swap in-game character models, hairstyles, palette colors, battle poses, and NPC/boss visual presets live in your offline sandbox. |

| Events, Dice & Darkling Sandbox | World Map, Towns & Continent Castles |
| :---: | :---: |
| ![Events Dice and Darkling](./docs/screenshots/07-events-dice-darkling.png) | ![World Castles and Towns](./docs/screenshots/08-world-castles-towns.png) |
| Toggle fixed spinner/dice rolls, Darkling contracts, weekly/turn counters, Chapter progression, and encounter behaviors for testing routes quickly. | Dedicated **Continent Castles (`7` Castles)** manager kept strictly separate from the **Towns (`50` Towns)** editor, with one-click owner reassignment, investment levels, teleporter, and battle sandbox controls. |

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

## VirusTotal Security Report

Every release executable is scanned transparently on VirusTotal before publishing:

- **VirusTotal Analysis Report:** [View Full Report on VirusTotal](https://www.virustotal.com/gui/file/a326c4a8faed4f4b600d0231bd80e7fd2c2635efdf5b52152138d135fc045792)
- **Detection Ratio:** **`5 / 68` security vendors flagged this file** (`63 / 68` Clean / Undetected)
- **Evaluated SHA-256:** `a326c4a8faed4f4b600d0231bd80e7fd2c2635efdf5b52152138d135fc045792`

<details>
<summary>Breakdown of the 5 / 68 Heuristic Detections (Click to expand)</summary>

| Vendor | Flagged Classification | Likely Cause |
| :--- | :--- | :--- |
| `Arctic Wolf` | `Unsafe` | Generic single-file PyInstaller heuristic |
| `Bkav Pro` | `W32.Malware.22CE4365` | Unsigned compressed PyInstaller bootloader |
| `DeepInstinct` | `MALICIOUS` | ML score on unsigned executable with Win32 memory APIs |
| `Microsoft` | `Trojan:Win32/Wacatac.C!ml` | Common `!ml` heuristic for unsigned PyInstaller trainers (`ReadProcessMemory`/`WriteProcessMemory`) |
| `SecureAge` | `Malicious` | Unsigned binary + process attach heuristic |

All **63** remaining engines (including Kaspersky, Bitdefender, Avast, ESET-NOD32, Malwarebytes, CrowdStrike Falcon, Google, and AhnLab-V3) marked the executable **Undetected / Clean**. Always verify the SHA-256 checksum after downloading.

</details>

![VirusTotal Scan Result](./docs/screenshots/10-virustotal-scan.png)

---

## FAQ & Troubleshooting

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
