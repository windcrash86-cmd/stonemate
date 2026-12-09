<div align="center">

# StoneMate

**Hand the repetition to StoneMate and keep your attention on the game.**

Boss summon · Auto revive · Auto fishing · Equipment management<br>
A Windows desktop companion for mobile games running on LDPlayer or BlueStacks.

[**Official website**](https://stone-mate.cloud/) · [**Download**](https://stone-mate.cloud/) · [**Release notes**](https://stone-mate.cloud/)

![latest release](https://img.shields.io/badge/latest-v3.2.73%20%C2%B7%202026--11--25-1f6f43?style=flat-square)
![platform](https://img.shields.io/badge/platform-Windows%2064--bit-0078D4?style=flat-square)
![emulators](https://img.shields.io/badge/emulators-LDPlayer%209%20%C2%B7%2014%20%C2%B7%20BlueStacks-555555?style=flat-square)

</div>

---

## Overview

StoneMate is a Windows application that runs beside a mobile game inside an
Android emulator. It reads the game screen, takes over the repetitive parts of
play — summoning a boss, reviving the party, fishing, and sorting equipment —
and keeps a running log of what it did, so a session can continue while the
player is away from the keyboard.

- **Windows 64-bit**, shipped as a single ZIP bundle — no Python installation required
- **LDPlayer 9 · 14** officially supported, **BlueStacks** in test support (Pie 64-bit)
- Settings, sign-in, and equipment rules are stored separately per emulator, so switching emulators keeps each setup
- Automatic updates from v3.2.68 onward; the update is checked, signed, and applied only while nothing is running

### 한국어 소개

StoneMate는 PC 앱플레이어(LDPlayer 9·14 공식 지원, BlueStacks 테스트 지원)에서 실행되는 모바일
게임 화면을 인식해 **보스 소환, 자동 부활, 자동 낚시, 장비 정리**를 대신 수행하는 Windows 64비트
프로그램입니다. 실행 로그로 진행 상황을 확인할 수 있고, 앱플레이어별로 설정·로그인·장비 규칙을
따로 보관합니다. 최신 버전과 변경 내역, 이용권 안내는 공식 웹사이트
[**stone-mate.cloud**](https://stone-mate.cloud/)에서 확인하실 수 있습니다.

## Features

| Feature | What it does |
| --- | --- |
| **Boss summon** | Summons the boss and moves in the direction chosen on a circular dial (1° steps; *None* skips the movement). Optionally turns to face 3 o'clock after moving. |
| **Auto revive** | One switch enables both death detection and revival. Watches the whole party or only the selected parties, respects the death-count threshold and retry interval, and never sends input during a real boss fight or a wipe transition. |
| **Auto fishing** | Casts, watches the bite, and controls the reel, with a target fish and bait / failure limits. Supports MAX cast and reel timing on LDPlayer 14. |
| **Equipment management** | Per-tamer option rules (1–2 extra options each) are compared against the game's recommended gear, then the item is equipped or dismantled. Locked, worn, and shared items are protected; unreadable stats are skipped and logged instead of guessed. Runs with no root, and can work alongside a boss run — if the bag fills up, equipment handling clears it and the boss run resumes. |
| **Capture equipment auto-equip** | While auto-equip is on, handles the capture level-up window and resumes capture on the hunting screen. |
| **Logs & diagnostics** | A live run log, the original log, the log folder, and popup-repeat diagnostics, so an unexpected stop can be traced afterwards. |

## Supported environment

| Item | Requirement |
| --- | --- |
| OS | Windows 64-bit |
| Emulator | **LDPlayer 9 · 14** (official) · **BlueStacks** (test support, Pie 64-bit instance) |
| ADB | Local debugging enabled in the emulator settings |
| Root | Not required for boss and equipment features; required for fishing on LDPlayer |
| Screen | Vertical 9:16, 900×1600 or higher (BlueStacks 900×1600 – 1440×2560) |
| Python | Not required — the ZIP bundles everything |

> Keep `StoneMate.exe` together with its `_internal` folder. Moving the EXE on its own will not run.
> BlueStacks support is a test release; Android 11 and 13 instances are not covered by it.

## Latest releases

| Version | Date | Highlights |
| --- | --- | --- |
| **v3.2.73** | 2026-11-25 | Resumes auto capture after the capture level-up window; returns from equipment dismantling to boss summoning. |
| v3.2.72 | 2026-11-23 | Fixes screen reading on some LDPlayer PCs where the one-time test passed but a run could not read the game screen. |
| v3.2.71 | 2026-11-12 | Ticket purchase now opens a fixed, server-managed store link; existing tickets and settings are preserved. |
| v3.2.70 | 2026-11-05 | Fixes repeated LDPlayer reconnection on some PCs; keeps boss and equipment settings. |
| v3.2.69 | 2026-10-31 | Compact window with pinned Start/Stop and run-log buttons; move timing and revive conditions on one screen. |

The full changelog and the current download are on the official website:
<https://stone-mate.cloud/>

## Plans

- **Boss summon and movement** — free to use.
- **Non-boss revive, auto fishing, and equipment features** — require a usage pass.

Tickets are purchased through the store link shown in the app (the app provides a
`SM-` purchase UID to enter with the order). Current conditions and prices are
listed on the purchase page linked from the website.

## Links

- Official website & download: <https://stone-mate.cloud/>
- Release notes: <https://stone-mate.cloud/>
- Support: the customer-centre button inside the app (KakaoTalk open chat)

## About this repository

This repository is **documentation only**. StoneMate is proprietary software
distributed through its official website; no source code, binaries, or licence
keys are published here. Product names, emulator names, and game names are the
property of their respective owners.

---

<sub>Maintained by [@windcrash86-cmd](https://github.com/windcrash86-cmd) · Builder & developer of StoneMate</sub>
