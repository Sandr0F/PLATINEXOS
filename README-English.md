# PLATINEXOS Portable 1.1.0

[English](README.md) | [Português (Brasil)](README-pt-BR.md) | [Español (Latinoamérica)](README-Espanol.md)

[Release notes](Release/RELEASE-en-US.md) · [Changelog](CHANGELOG.md) · [Security](RELATORIO-DE-SEGURANCA-en-US.md) · [Steam Web API Key](Guia-Steam-Web-API-Key/GUIA-en-US.md) · [Migration & Recovery](MIGRATION-BACKUP-AND-RECOVERY.md) · [Real application screenshots](IMAGENS-en-US.md)

PLATINEXOS is a free, independent application designed for players who enjoy tracking their achievements, completing games, and organizing their Steam progress.

With it, you can follow your entire library in one place, identify games close to reaching 100%, organize favorites, set personal goals, and browse your achievements even without an internet connection.

Available for **Windows 11 x64**, with an interface in **Brazilian Portuguese**, **American English**, and **Latin American Spanish** *(while the interface is trilingual, certain editorial guide contents may remain in their original language)*.

![My Steam — PLATINEXOS 1.1.0](Imagens-Release-1.1.0/01-App-Showcase/01-my-steam-en.png)
![Overview — PLATINEXOS 1.1.0](Imagens-Release-1.1.0/01-App-Showcase/02-overview-en.png)

*See all 14 application screenshots and security reports in [Real application screenshots](IMAGENS-en-US.md).*

The application does not unlock achievements on Steam, modify games, or alter save files. It is not affiliated with, sponsored by, or endorsed by Valve Corporation. Steam is a trademark of Valve Corporation.

PLATINEXOS is provided under a free-of-charge license for personal and non-commercial use, with closed proprietary source code, as set out in the [Terms of Use](TERMOS-DE-USO-English.md). Third-party components retain their own licenses.

## Key Features

- **Full library tracking:** view your games, unlocked achievements, pending achievements, completion percentage, and overall account progress.
- **Near Completion highlights:** quickly spot games that have a known catalog, at least 1 unlocked achievement, and between 1 and 10 remaining achievements to reach 100%.
- **Per-account favorites:** pin your favorite games in the sidebar to keep individual progress and a combined summary in view.
- **Personal goals and missable achievements:** track custom progress targets and flag missable achievements without altering official Steam data.
- **Multiple accounts and offline browsing:** switch between registered Steam accounts and review previously synced data without needing an active internet connection.
- **Built-in trilingual Help:** *How to use* guide and *Frequently asked questions* available directly inside the app in all three languages.

## What's New in 1.1.0

- **Five collective sync modes + single-game sync:** choose between **Full library**, **Selected games**, **Pending and outdated**, **Favorites only**, and **Recent games**, or refresh a single title with **Sync this game** (preserving the last collective sync timestamp).
- **Safe cancellation and manual resume:** stop a collective sync in progress while preserving already saved results; eligible collective plans can be resumed with **Resume** within 7 days counted from the plan's recorded start, on the same account and mode.
- **Faster subsequent syncs:** smart reuse of previously validated achievement catalogs per account, game, and language, reducing redundant Steam requests and respecting service rate limits.
- **Expanded discovery for large libraries:** broader coverage of eligible titles returned by the Steam Web API, enabling more accurate tracking of large libraries.
- **Special categories:** automatic identification of titles with terracotta badges (**FREE TO PLAY**, **SOFTWARE**, **PLAYTEST**, **BETA**, **DEMO**), a dedicated sidebar counter, and subcategory filtering.
- **Expanded Recent games (45-day window):** includes titles played in the last 45 days when last-played data is available from the API (a PLATINEXOS product decision), falling back to the API's 14-day criterion when unavailable.
- **Persisted diagnostics:** detailed sync reports remain available even after closing and reopening the application.
- **Visual and usability improvements:** fixed searchable game selector, automatic dismissal of dropdown popups when moving or resizing the window, compacted sidebar layout, and expanded built-in Help.

## Official Download and Requirements

Download exclusively from the [official PLATINEXOS Releases](https://github.com/Sandr0F/PLATINEXOS/releases) *(links to 1.1.0 assets will be active upon release publication)*:

- Portable package: `PLATINEXOS-1.1.0-win-x64-Portable.zip`
- Integrity verification file: `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256`

### System Requirements
- **Officially supported operating system:** **Windows 11 x64** (the project declares Windows 11 64-bit as its minimum supported target).
- **Windows 10 x64:** tested complementarily as **experimental compatibility** only; not officially supported.
- **Dependencies:** the Portable package is *self-contained* (bundling .NET and Windows App SDK), requiring no prior runtime installation or Steam client to launch the app. Optional local installed-game detection reads Steam client files when present. Minimum CPU, memory, and free-space specifications have not been established without measurement.

## Installation and Upgrading

1. Read the [Terms of Use](TERMOS-DE-USO-English.md), [Privacy Policy](POLITICA-DE-PRIVACIDADE-English.md), and [third-party licenses](LICENCAS-DE-TERCEIROS.md).
2. Download `PLATINEXOS-1.1.0-win-x64-Portable.zip` and `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256` from the same official Release.
3. Verify the ZIP file integrity via SHA-256 (see [SHA-256 Verification and Security Checks](#sha-256-verification-and-security-checks)).
4. Extract **all** contents of the ZIP into a user folder (when upgrading from `1.0.0`, keep your previous folder and extract `1.1.0` into a separate folder). Do not run from inside the ZIP, copy only the EXE, or run with administrator privileges.
5. Launch `Platinexos.exe`. Updates in this Portable edition are downloaded manually.

## Data Migration and Recovery

All local data is stored in your Windows user profile at `%LOCALAPPDATA%\SteamAchievementTracker`:

- **Main database (`tracker-demo.db`):** stores your library, achievements, favorites, personal goals, sync plans, and effective duration/coverage history in SQLite schema **v11**.
- **Sync diagnostic reports (JSON):** stored at `%LOCALAPPDATA%\SteamAchievementTracker\sync-diagnostics\<SteamId>.json` for review after reopening the app.
- **Local caches:** stored at `%LOCALAPPDATA%\SteamAchievementTracker\Cache` (covers, achievement icons, avatar, and special-category classifications).

Saved Steam Web API credentials, when authorized, are stored separately in **Windows Credential Manager**, never in the application's data folder or SQLite database.

When opening version 1.1.0 with an earlier database, the app prompts for confirmation and automatically creates and verifies a backup before migrating to schema **v11**. If backup verification fails, migration is aborted. Databases migrated to v11 are not compatible with version `1.0.0`; returning to `1.0.0` requires closing all instances of the application and restoring a compatible backup (v9 or earlier) following [Migration and Recovery](MIGRATION-BACKUP-AND-RECOVERY.md).

## Security and Privacy

PLATINEXOS is designed to respect your account and local data:

- **Why the Steam Web API key is requested:** your personal key enables querying your library and achievements directly from Valve's official API, which requires key authentication for these read requests.
- **Read-only queries:** the app only reads public information and authorized data from your account.
- **No Steam password:** PLATINEXOS **never asks for your Steam password** or Steam Guard codes and never logs into your Steam account.
- **No achievement modification:** there are no features to unlock, lock, or alter Steam achievements.
- **Session-only or optional storage:** you can use the key for the current session only, or explicitly opt in to save it in **Windows Credential Manager** after successful authentication.
- **Sync on startup:** requires separate, explicit per-account authorization.
- **Independence:** PLATINEXOS is an independent application with no affiliation, sponsorship, or endorsement from Valve Corporation.

To obtain your personal key directly from Valve, visit: <https://steamcommunity.com/dev/apikey>

See also: [Privacy Policy (EN-US)](POLITICA-DE-PRIVACIDADE-English.md) · [Política de Privacidade (PT-BR)](POLITICA-DE-PRIVACIDADE.md) · [Política de Privacidad (ES-419)](POLITICA-DE-PRIVACIDADE-Espanol.md) · [Security Report (1.1.0)](RELATORIO-DE-SEGURANCA-v1.1.0.md)

## About the Steam Web API

The numbers displayed by PLATINEXOS reflect the data returned by the official Steam Web API for your account's available catalogs. Due to differences in criteria and API data availability, counts may differ from those shown on your public Steam profile:

- **100% completed games:** reflect full completion of the current achievement catalog; if a DLC or update adds new achievements, the completion percentage updates accordingly (Steam's historical recognition may use different criteria).
- **Recent games (45-day window / 14-day fallback):** uses the last 45 days from the API's last-played timestamp as a PLATINEXOS product decision (not an official Valve rule), falling back to the API's 14-day criterion when that data is unavailable.
- **Unavailable catalogs:** some titles do not have a catalog returned by the API and may require manual verification in the interface.

## SHA-256 Verification and Security Checks

In PowerShell, inside the folder where you downloaded the package:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\PLATINEXOS-1.1.0-win-x64-Portable.zip'
```

Compare the output hash with `6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B` and with the contents of `PLATINEXOS-1.1.0-win-x64-Portable.zip.sha256`.

- **VirusTotal (full ZIP, 2026-12-09):** `0/58` detections ([official report](https://www.virustotal.com/gui/file/6a8a7774648f065fe3386a133caa1c8f73a9aa355dacd64e5d4c366d136ab78b)).
- **Kaspersky OpenTIP (full ZIP, 2026-12-10):** `Clean` ([official report](https://opentip.kaspersky.com/6A8A7774648F065FE3386A133CAA1C8F73A9AA355DACD64E5D4C366D136AB78B/?tab=upload)).

> [!NOTE]
> The executable in this Portable edition is **unsigned** (`NotSigned`). Because of this, Windows may show a security prompt on first launch. SHA-256 verifies file integrity and antimalware scans reflect only the results reported by those external services at the time of analysis — neither replaces a publisher digital signature or constitutes an absolute security guarantee. Always verify the official source and **do not disable** Microsoft Defender, antivirus software, or system protections.

## Known Limitations

- Totals displayed by PLATINEXOS may differ from public Steam profile counters due to differing criteria between the Steam Web API and the Steam web/client UI, as well as catalog availability.
- The **Recent games** criterion (45 days) is a PLATINEXOS-specific rule when last-played data is available, with a 14-day fallback.
- Some games without an API-available catalog require manual user verification to indicate whether achievements exist.
- Unsigned executable.
- Only **Windows 11 x64** is officially supported; Windows 10 x64 was tested solely as experimental compatibility.

## Documentation and Support

- Guides and notes: [Release Notes (EN-US)](Release/RELEASE-en-US.md) · [Changelog](CHANGELOG.md) · [Steam Web API Key Guide](Guia-Steam-Web-API-Key/GUIA-en-US.md) · [Migration & Recovery](MIGRATION-BACKUP-AND-RECOVERY.md) · [Screenshots](IMAGENS-en-US.md)
- Legal & Security: [Terms of Use](TERMOS-DE-USO-English.md) · [Privacy Policy](POLITICA-DE-PRIVACIDADE-English.md) · [Copyright Notices](AVISOS-DE-DIREITOS-AUTORAIS.md) · [Third-Party Licenses](LICENCAS-DE-TERCEIROS.md) · [Documents & Licenses](DOCUMENTOS-E-LICENCAS-en-US.md) · [Security & Reliability](Seguranca/SECAO-SEGURANCA-E-CONFIABILIDADE-en-US.md)
- Issues and feedback: [GitHub Issues](https://github.com/Sandr0F/PLATINEXOS/issues) *(review full diagnostic reports before sharing so you do not expose titles, AppIDs, or details you prefer to keep private)*.

## Acknowledgments

Special thanks to **jhonyguest**, who dedicated part of his time to testing PLATINEXOS, sharing his experiences, and identifying scenarios that had not been encountered during initial testing.

His collaboration was essential to improving synchronization for large libraries and contributed directly to several improvements in version 1.1.0.