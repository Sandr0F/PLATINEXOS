# PLATINEXOS 1.1.0 — Windows 11 x64 Portable

[English](RELEASE-en-US.md) | [Português (Brasil)](RELEASE-pt-BR.md) | [Español (Latinoamérica)](RELEASE-es-419.md)

[README (EN-US)](../README.md) · [Changelog](../CHANGELOG.md) · [Migration & Recovery](../MIGRATION-BACKUP-AND-RECOVERY.md) · [Security Report 1.1.0](../RELATORIO-DE-SEGURANCA-v1.1.0.md)

**PLATINEXOS** is a free, independent application for **Windows 11 x64**, built for players who enjoy tracking their achievements, completing games, and organizing their Steam progress, including offline browsing of saved data. It is not affiliated with, sponsored by, or endorsed by Valve Corporation. Steam is a trademark of Valve Corporation. The application does not unlock achievements on Steam, modify games, or alter save files.

> For historical notes from the initial release, see tag [`v1.0.0`](https://github.com/Sandr0F/PLATINEXOS/releases/tag/v1.0.0) in official Releases.

## What's New in 1.1.0

- **Five sync modes + single-game sync:** **Full library**, **Selected games**, **Pending and outdated**, **Favorites only**, and **Recent games**, plus **Sync this game** on each title (preserving the last collective sync record).
- **Safe cancellation and manual resume:** stop a collective sync and use **Resume** within 7 days counted from the plan's recorded start, on the same account and mode.
- **Expanded discovery and faster subsequent syncs:** broader coverage of Steam Web API titles, reuse of validated catalogs per account/game/language, adaptive spacing, and API rate-limit handling.
- **Special categories:** terracotta badges (**FREE TO PLAY**, **SOFTWARE**, **PLAYTEST**, **BETA**, **DEMO**), dedicated sidebar counter, and subcategory filtering.
- **Recent games (45-day window):** includes titles played within the last 45 days when last-played data is available from the API (a PLATINEXOS product decision), with a 14-day fallback.
- **Persisted diagnostics and expanded Help:** detailed diagnostic reports saved locally in JSON (`%LOCALAPPDATA%\SteamAchievementTracker\sync-diagnostics\<SteamId>.json`) for review after reopening the app, plus updated trilingual built-in Help.

## Fixes and Refinements

- **Near Completion** refined to require a known catalog, at least 1 unlocked achievement, and 1–10 remaining achievements.
- Fixed searchable game selector (continuous typing focus, removal of redundant tooltip, and prevention of unintended dropdown reopening after selection).
- Automatic dismissal of dropdown popups when moving or resizing the window.
- Compacted favorites sidebar layout while preserving two-line game titles.

## Installation, Upgrading & Data Migration

1. Download `PLATINEXOS-1.1.0-win-x64-Portable.zip` and `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256` exclusively from [official Releases](https://github.com/Sandr0F/PLATINEXOS/releases).
2. In PowerShell, from your download folder, verify the hash:
   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLATINEXOS-1.1.0-win-x64-Portable.zip'
   ```
   Expected package SHA-256: `6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B` (`102,949,608` bytes).
3. Extract **all** contents of the ZIP into a separate user folder (when upgrading from `1.0.0`, keep your previous folder).
4. Launch `Platinexos.exe` without administrator privileges.
5. Your data remains in `%LOCALAPPDATA%\SteamAchievementTracker`. Upon confirming migration to SQLite schema **v11**, a backup of the previous database is automatically created and verified. Returning to `1.0.0` requires closing all instances of the app and restoring a v9 or earlier backup following [Migration & Recovery](../MIGRATION-BACKUP-AND-RECOVERY.md).

## Requirements, Security & Transparency

- **Official platform:** Windows 11 x64 (Windows 10 x64 tested only as experimental compatibility).
- **Digital signature:** the executable is unsigned (`NotSigned`); verify the official SHA-256 without disabling antivirus or Windows security protections.
- **Antimalware checks (full ZIP):** VirusTotal `0/58` detections on 2026-12-09 ([report](https://www.virustotal.com/gui/file/6a8a7774648f065fe3386a133caa1c8f73a9aa355dacd64e5d4c366d136ab78b)) and Kaspersky OpenTIP `Clean` on 2026-12-10 ([report](https://opentip.kaspersky.com/6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B/?tab=upload)). These checks do not constitute an absolute security guarantee.
- **Privacy and Steam Web API:** PLATINEXOS never asks for your Steam password, performs read-only queries using your personal key (`https://steamcommunity.com/dev/apikey`), and stores the key only in **Windows Credential Manager** when explicitly authorized (never in the application's data folder). Counts may differ from your public Steam profile depending on API criteria and catalog availability.

## Acknowledgments

Special thanks to **jhonyguest**, who dedicated part of his time to testing PLATINEXOS on large libraries, sharing his experiences, and contributing directly to several improvements in version 1.1.0.
