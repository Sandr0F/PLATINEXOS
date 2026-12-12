# Portable Migration, Backup, and Recovery

[English](MIGRATION-BACKUP-AND-RECOVERY.md) | [Português (Brasil)](MIGRACAO-BACKUP-E-RECUPERACAO.md) | [Español (Latinoamérica)](MIGRACION-RESPALDO-Y-RECUPERACION.md)

This guide describes the **v11** data format used in version **1.1.0**. Public version **1.0.0** supports database schema v9 or earlier.

## Before Upgrading

1. Close PLATINEXOS. Copy `%LOCALAPPDATA%\SteamAchievementTracker` to a safe, private location. It may contain `tracker-demo.db`, the `tracker-demo.db.sync-state` auxiliary folder, backups, preferences, reports in `sync-diagnostics`, and caches in `Cache`.
2. Keep your previous application folder intact. Extract the full new package (`PLATINEXOS-1.1.0-win-x64-Portable.zip`) into a separate folder without mixing files from different versions.
3. Launch the new version under the same Windows user account. When an earlier database is detected, the app asks for confirmation before migrating. If you cancel, migration does not start.
4. If confirmed, the app creates and verifies a local backup in the previous format inside the database folder before upgrading to **v11**. If backup verification fails, the database upgrade does not proceed. Keep both that backup and your manual copy.

Migration keeps the same data path and preserves earlier records, including achievements, favorites, and personal goals. Any saved Steam Web API key (when authorized) is stored separately in **Windows Credential Manager**, never in the application's data folder. Database files and local backups are not encrypted by PLATINEXOS.

## Returning to Public Version 1.0.0

1. **Close all instances of the application**, including any older version window. Confirm that you have a backup in **v9 or earlier**, identified by the pre-migration backup or a reliable record. A v10 backup restores v10 and will not work with `1.0.0`. If the origin is uncertain or a compatible backup is missing, preserve the files and ask for guidance before proceeding.
2. Make a private copy of your current data and keep the original compatible backup intact. Move the current `tracker-demo.db` to a safe folder outside the active directory, along with `tracker-demo.db.sync-state` if present and any auxiliary files. Keep this set separate from the restored copy.
3. Place **a copy** of the compatible database at `%LOCALAPPDATA%\SteamAchievementTracker\tracker-demo.db`. Launch `1.0.0` from its own folder and check your account and records before syncing again.
4. If the copy fails to open, close the app and preserve both states for troubleshooting. Do not attempt to open or convert a v11 database with the older executable.

When restoring a **v11** backup, with all instances closed, back up the active set first and restore the matching auxiliary folder when available. Restoration recovers the state of the chosen backup; changes made after that backup was created will not appear.

[Back to README (EN-US)](README.md) · [Security Report](RELATORIO-DE-SEGURANCA-en-US.md)
