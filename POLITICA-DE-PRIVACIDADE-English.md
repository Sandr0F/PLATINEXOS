# PLATINEXOS Privacy Policy

Application version: 1.1.0 · Privacy Policy version: 1.1.0 · Effective date: December 5, 2026 · PLATINEXOS database schema version: 11.

*(The application version, the Terms of Use version, this Privacy Policy version, and the database schema version are separate identifiers.)*

## Application and purpose

PLATINEXOS, developed by Sandr0F, is a free, independent application with no affiliation with Valve Corporation. It uses Steam data to display your library, achievements, and progress. Favorites, goals, manual confirmations, game synchronization selections, and preferences are used to organize your experience in the application.

## Data used

You can provide your SteamID64 or profile URL and a personal Steam Web API key. Depending on what Steam returns and the operation chosen — among the five library synchronization modes (**Full library**, **Selected**, **Pending and outdated**, **Favorites only**, and **Recent games**) or the additional single-game synchronization feature (**Sync this game**) — the application may retrieve the profile identifier and name, library, AppIDs, game metadata, achievement names and descriptions, icons, progress, and unlock dates.

Exclusively in **Recent games** mode, the application queries the `IPlayerService/GetRecentlyPlayedGames` endpoint to identify the AppIDs of games recently played on the account. PLATINEXOS does not store behavioral playtime history returned by that query; however, the AppIDs selected for synchronization may be recorded locally in that run's synchronization plan and technical records.

The application may also store locally, per Steam account, synchronization preferences (such as the chosen mode), individual game selections for synchronization, synchronization dates and results, synchronization plans, pause/interruption and resume state, cooldown windows after temporary rate limits (such as HTTP 429), technical attempt and HTTP failure records, cached images, and personal records you create. The database stores one achievement catalog locally per Steam account and game, along with its language and validation date. Reuse requires a valid catalog in the same language and does not replace checking individual progress. The database may also store measured effective duration, execution segments and checkpoints, and the timing coverage state. Partial duration is a known lower bound. A run without a measurement has no available duration.

When Steam returns a temporary rate limit (HTTP 429), the cooldown deadline may be recorded in the database for a paused run or in auxiliary files for initial requests. Both records may affect the cooldown after reopening the application. If two valid deadlines exist for an account, the later one applies. Before the account is identified, a cooldown recorded while resolving a custom profile address may also delay new manual synchronization attempts, even if you change the address or enter a SteamID64. This cooldown ends at the recorded time and is not assigned to an account that has yet to be identified.

Optional detection of installed games reads the Steam client's local files and manifests. PLATINEXOS does not modify games or save files.

## Credentials and synchronization at startup

The Steam Web API key stays in memory during the session unless you choose to save it in Windows Credential Manager. In that case, it is associated with the Windows user. The application sends the key to the official Steam Web API endpoint for operations that require it. The application does not ask for your Steam password or Steam Guard codes and does not store the key in the local database, cache, or preferences.

Synchronization at startup takes place once and only if the active Steam account is authorized through **Sync this Steam account when PLATINEXOS opens** and a saved key is available. Saving the key is a separate decision. Clear this option in Settings to revoke authorization for the account without removing the key. Without authorization, you can sync manually with a valid key, either saved or used only in memory. Acceptance of the Terms of Use is not the same as consent for personal data processing and does not replace specific choices regarding credentials or automatic synchronization.

If you suspect that the key has been compromised, revoke it and register another on [Valve's official Steam Web API key page](https://steamcommunity.com/dev/apikey). Then remove the old key saved in PLATINEXOS and enter the new one. Removing the key from the application does not revoke it with Valve.

## Where data is stored

The application keeps the local database (version 11 of the PLATINEXOS database schema), any backup copies created before schema migrations, preferences, synchronization plans and technical records, and caches in the `%LOCALAPPDATA%\SteamAchievementTracker` folder of the Windows profile in use. The saved credential, if you choose to save it, is kept in Windows Credential Manager. Acceptance of the Terms of Use is recorded separately in `%LOCALAPPDATA%\PLATINEXOS\terms-acceptance.json`, with the Terms of Use version, document identifier, and acceptance date and time in UTC. Startup synchronization authorization is stored per Steam account in the `StartupSynchronization` subfolder in the same Windows profile.

The local `%LOCALAPPDATA%\SteamAchievementTracker\tracker-demo.db.sync-state` folder is created next to the database when needed to help respect temporary Steam Web API rate limits. It may store the dates and times until which a request must wait, file names derived from SHA-256 hashes of SteamIDs64 or custom profile address identifiers, and, in mapping files, the last SteamID64 resolved for a custom profile address, in plain text. These hashes can be matched against known identifiers. The folder does not store Steam Web API keys, passwords, full URLs, or Steam responses. Temporary files containing the same types of data may remain after an interrupted write.

The application writes these files to the device in the country where it is physically located at the time of writing. If the device is taken to another country, the stored files may travel with it. The application does not use geolocation to determine the country. The developer does not receive these files or maintain a server to store them. Processing by Valve — including any international storage or processing under Valve's responsibility pursuant to the [Steam Web API Terms of Use](https://steamcommunity.com/dev/apiterms) and the [Valve Privacy Policy](https://store.steampowered.com/privacy_agreement/) — and copies made by the user or backup services follow those services' rules.

Different Windows accounts use separate local profiles. People sharing the same Windows account may have access to data stored in that profile. The application does not encrypt the local database, local backups, or cache files.

Manual update checks may keep a coordination file at `%LOCALAPPDATA%\PLATINEXOS\updates\check.lock`. The application does not use this file to store the key or Steam data.

## External connections and diagnostics

Requests to the Steam Web API transmit the API key and the identifiers and parameters needed for the operation to Valve, depending on the request type (including `GetOwnedGames`, achievement queries, and, when **Recent games** mode is used, `GetRecentlyPlayedGames`). Valve's processing is independent of PLATINEXOS's local storage. The Steam store and content delivery networks may receive requests for metadata, covers, and icons. At startup, the by Sandr0F signature may query the [public Steam profile of Sandr0F](https://steamcommunity.com/id/Sandr0F/) over HTTPS in XML format (`?xml=1`) and download its avatar from Steam image servers. This query does not use your Steam Web API key. These services may receive connection information, such as the IP address. Links opened in the default browser by user action — including **View on Steam** (which may open the official Steam store page or the official Steam Community Hub for the corresponding AppID without sending your API key), guides, and voluntary contribution options — follow the policies of the respective sites. [Valve Privacy Policy](https://store.steampowered.com/privacy_agreement/)

PLATINEXOS does not implement its own telemetry, advertising, or automatic reporting to the developer. Detailed Steam Web API diagnostics are optional and presented in the application before execution. Detailed session performance measurements, such as request timings and counts, may appear in Synchronization details. **Copy full report** copies text to the Windows clipboard only when the user chooses it. The report may include game titles, AppIDs, and timestamps. Review the text and remove sensitive information before sharing. The technical summary omits the Steam Web API key, other credentials, authenticated URLs, SteamID64, and local paths. The full report includes that summary and does not include those details as separate fields. It filters recognizable patterns in titles from Steam, which may still contain identifying information. Review it before sharing.

In the Portable edition, the Check for updates button queries the public GitHub API for Releases of Sandr0F/PLATINEXOS, without sending the Steam Web API key. This query is manual and may transmit connection information to GitHub; it does not automatically download or install updates.

## Retention, expiration, and control of local data

Local storage lets you consult previously loaded data without synchronizing again. Per-account synchronization mode preferences and individual game selections are overwritten locally when you change them in the application.

An interrupted, paused, or canceled collective plan can be resumed with the same account and mode if work remains and the plan is eligible. The window is up to **7 days** from the plan's recorded start, subject to any indicated cooldown. Resuming is also subject to service availability, temporary limits, and other conditions imposed by the Steam Web API. After that 7-day window, the plan expires only for resume purposes (a new synchronization creates a new plan), **without automatically deleting** historical plan records or technical records from the local database. The application also does not automatically delete the local database, backups created before schema migrations, or per-account preferences after a set period. To make a manual backup of the local database, close the application before making the backup.

When a cooldown expires, it stops blocking new requests, but the files in the auxiliary folder are not automatically deleted. The records may be replaced with newer information and have no fixed automatic deletion period. To preserve auxiliary cooldowns in a manual backup, close all instances of the application and include `tracker-demo.db.sync-state`, if present, with the corresponding database. The automatic pre-migration backup contains only the database. Restoring only the database recovers the deadlines in that copy and may omit auxiliary deadlines.

Before migrating an earlier database to schema v11, the application displays a notice. After you confirm, it creates and verifies a local backup in the earlier format, in the database folder. Migration stops if the backup cannot be verified. Databases migrated to schema v11 are incompatible with public version 1.0.0 of PLATINEXOS. Public version 1.0.0 accepts a v9 or earlier database. To return, close the application, preserve your current data, and restore a compatible copy. A v10 backup restores v10. The restored database returns to the state saved in the backup and does not include later changes. Created backup copies remain under your local control and are not sent to third parties.

**How to stop future automatic synchronizations:** select the Steam account in Settings and clear **Sync this Steam account when PLATINEXOS opens**. The saved key and previously synchronized data remain. You can remove the key separately.

**How to remove local data:** close PLATINEXOS completely. If desired, make a backup first. Then, in File Explorer, open `%LOCALAPPDATA%\SteamAchievementTracker` and delete the files in that folder that you no longer want to keep. To delete all application files stored in that folder, delete the entire folder. Depending on the files present, this may permanently remove the local database, backups created before migrations, per-account synchronization preferences and selections, synchronization plans, technical attempt and failure records, goals, manual confirmations, startup synchronization authorizations, and caches. Do not do this if there is information you want to preserve. To also remove the local record of acceptance of the Terms of Use, separately delete `%LOCALAPPDATA%\PLATINEXOS\terms-acceptance.json`, if it exists; deleting it may require you to accept the terms again when opening the application. Separately remove any key stored in Windows Credential Manager, preferably through the application itself. Deleting local files does not remove data held by Valve or backups made by third parties.

These instructions refer to the known storage used by this Portable version (version 11 of the PLATINEXOS database schema) and do not automatically delete data in external services.

## Data subject rights, scope limits, and support messages

Under applicable data protection laws (such as Brazil's General Data Protection Law — LGPD, where applicable), you may exercise rights such as confirmation of processing, access, correction, deletion, and revocation of consent where processing is based on consent.

**Limits of the developer's scope:**
- **Local data on your computer:** the developer does not remotely access, collect, or control the database, backups, credentials, or caches stored on your device; you exercise direct local control over those files using the instructions in the previous section.
- **Data held by Valve or third parties:** requests concerning data stored by Valve (Steam) or external websites opened in your browser must be directed to the respective controllers under their own policies.

**Handling of messages sent to the support and privacy email:** if you voluntarily send information by email to [platinexos@gmail.com](mailto:platinexos@gmail.com), the information provided will be used solely to review and respond to your request (including privacy requests or any request to remove named acknowledgments in future versions). Such messages are kept in the email inbox only for as long as needed to handle the request or comply with any applicable legal obligation, and you may request their deletion via the same address.

## Contact and support

For technical questions, problem reports and suggestions, use PLATINEXOS GitHub Issues: [https://github.com/Sandr0F/PLATINEXOS/issues](https://github.com/Sandr0F/PLATINEXOS/issues). This channel is public. Do not share access keys, passwords, local databases, database backups, personal information, unreviewed reports or screenshots containing sensitive data. For private or privacy-related matters, contact [platinexos@gmail.com](mailto:platinexos@gmail.com).

**Private privacy contact:** [platinexos@gmail.com](mailto:platinexos@gmail.com). Use this address for requests involving personal data. Do not send that data to public GitHub Issues.
