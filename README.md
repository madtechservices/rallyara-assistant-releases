# Rallyara Assistant preview

Rallyara Assistant runs the Last Asylum packet scanner from one desktop application with saved bot profiles, emulator discovery, delayed startup and automatic Rallyara delivery. Evony support and additional alliance tools are planned, not included in this preview.

Version **0.1.0a5** adds saved scan choices for each bot: server map, ranks, own alliance members, selected alliances and the top 1–100 alliances by alliance might. It retains in-app Windows preview updates, first-start player ID detection on supported Windows BlueStacks instances, Rallyara branding and run history.

Download installers and release notes from:
https://github.com/madtechservices/rallyara-assistant-releases/releases

The application source repository remains private. This public repository distributes installers and documentation only. Packaged Python bytecode is not a guarantee against inspection or reverse engineering.

## Windows setup

1. Download the Windows x64 setup executable from the release page. This preview is unsigned; only proceed if you trust the publisher and the exact release source. Windows may show an unknown-publisher or SmartScreen notice.
2. Keep your existing working scanner until the installed app completes a real scan, sends accepted observations to Rallyara, and successfully reopens with its saved profiles.
3. Install for your Windows user. Python is included. Existing BlueStacks/MEmu with the game installed, ADB access, Wireshark `dumpcap` with Npcap/capture permission, and Tesseract with English language data remain prerequisites.
4. Open **Connection**, save the correct Rallyara environment and site address, then import the appropriate controller-key JSON for this computer (`key_id` and `secret`). The key needs `meta:read`, `metadata:read`, `observations:write`, and grants for every selected server with collection enabled. Keep the key private. **Test connection** verifies environment and metadata access; confirm a real processed upload to prove write access.
5. Open **Bots**, choose **Find devices**, then **Add bot**. Select the Android instance, confirm its home server and choose an adapter. On Windows BlueStacks, leave **Player ID** blank to detect it on first start; this restarts the game in that selected instance. Other instances need the native player ID entered manually. **Automatic** adapter selection works when one suitable adapter is unambiguous; otherwise select it explicitly.
6. Select the saved bot in the table, then use **Check setup** and **Start bot** in the toolbar above the table. **Stop bot** stops that bot. **More actions** contains duplicate and remove. Start with a home-map scan on the known working BlueStacks instance. Bookmark visits collect the visited area of selected servers; they do not claim exhaustive remote-server coverage.
7. Check **History** for saved run results and upload status. The **Troubleshooting** log provides diagnostics. Queued, captured and processed-by-Rallyara states are distinct.

The full-home-map BlueStacks route also needs the existing centered Zoom control bound to **Numpad Subtract**, the correct instance window title and no unrelated host input during navigation.

Supported navigation resolutions are 1080×1920 and 2160×3840. Discovering an emulator does not guarantee its screen layout is calibrated. Player facts come from packets; Tesseract remains necessary for existing navigation/menu checks.

Player ID detection accepts only an own-account packet from a network connection attributed to the selected BlueStacks process and matching the configured home server. It does not choose an ID from nearby players or other emulators. If the game stays on the city screen, open **World map** while detection runs. If attribution is unavailable, let the game load on its home server and retry, or enter its ID in **Edit bot**. After detection succeeds, the saved ID is reused and normal scans continue checking the account identity. Detection on physical BlueStacks hosts remains part of preview acceptance testing.

## Choose what each bot scans

Open **Edit bot** and choose the scan tasks you want. Existing profiles keep **Server map** selected until you change them.

| Choice | What it collects |
| --- | --- |
| Server map | The configured home-map sweep or selected bookmark visits. Bookmark visits cover the visited area, not a whole remote server. |
| Rankings | Choose alliance might, player might and/or alliance kills. These are the three boards currently verified by the packet decoder. |
| Own alliance members | Uses the selected account's own alliance from its fresh game session. |
| Selected alliance members | Choose from the searchable list of alliances already observed on this home server. |
| Top alliances | Read the current alliance-might board and scan members of the top **1–100** alliances. |

You can combine choices, or turn off **Server map** for a ranking/roster-only run. Tasks run sequentially within each bot's Android instance. An alliance selected in more than one way is scanned once per roster pass.

Run a server-map or alliance-might scan first to populate the alliance picker, then edit the bot and select its alliances. The list is shared by bots using the same game and home server; it is not mixed with another server's list. It shows observed alliances, not a guaranteed complete directory. If an alliance changes its tag, refresh the catalogue and retry.

Rank and roster tasks currently use the calibrated **Windows BlueStacks** navigation and operate on the account's **home server**. They require the correct instance window title and a supported portrait resolution. The server/bookmark list controls map visits only. Other ranking categories, remote-server ranking navigation and action-based alliance tools are not enabled in this preview.

Rallyara receives roster observations for **review**. Capturing a roster does not automatically add/remove group members or assign leadership roles. A partial task retains the confirmed observations and records what could not be completed.

## Bot history and statistics

Version **0.1.0a2** adds a **History** tab. Filter by bot or view all bots, then select a run to see its servers, start/finish times, duration, outcome, upload status and any recorded error. History survives app restarts and removing a bot profile.

Player observations count the distinct player records observed within the associated scan. Summing runs can count the same player again; these totals are not a unique-player population or proof that the whole server was scanned. Accepted and rejected uploads come from recorded Rallyara receipts and can include observations other than players. Queued counts represent observations still awaiting a final upload outcome. A scan can complete while delivery remains queued or needs attention.

Unknown counts appear as **—**, not zero. Summary metrics include finalized runs with known values; an interrupted run can have an unknown finish time or duration. History starts with this update. Earlier captures remain on disk, but the app does not invent historical runs or statistics from them.

## Delayed launch and recovery

Enable emulator launch and select a countdown/game delay when needed. The optional RDP-disconnect wait lets you press Start, disconnect without signing out, then reconnect after the instance opens. This depends on the Windows host's graphics/session configuration.

Troubleshooting previews affected BlueStacks processes before recovery. Stop other Assistant bots first and review the confirmation. Recovery does not delete Android instances or their data.

## Updates

The app checks the public release feed on startup. Installed previews can receive later previews; stable installs only receive stable releases. **View releases / manual installation** opens the trusted public release page at any time.

On Windows, stop all bots, choose **Download update**, then **Install update**. Confirm the unsigned-preview notice if you trust the release source. Assistant checks the downloaded file again, opens the installer and closes itself only after launch succeeds. Complete the installer and reopen Assistant. If verification or launch fails, the app stays open and shows the error.

**Upgrading from a1, a2 or a3:** those versions have the Install button disabled. Download and run the latest Windows installer manually once, with Assistant and all bots closed. Subsequent updates can use the in-app installation flow.

Downloads are checked against GitHub's SHA-256 digest. That integrity check is not a Windows publisher signature. These preview installers remain unsigned, so Windows may show its normal publisher/security notices. Invalid signatures and failed checksums are rejected; configured release-signing requirements cannot be bypassed by preview consent. Linux updates still require extracting the new archive.

Profiles, history and captures are stored separately under `%LOCALAPPDATA%\RallyaraAssistant` and survive upgrades/uninstall. Never copy encrypted credentials between Windows computers; import a suitable key on each computer. Keep the previous tested installer and a settings backup for rollback.

## Linux

The x64 Linux archive includes the application runtime. Extract it into a new version directory and run `RallyaraAssistant`. An interactive desktop, existing ADB/capture dependencies with capture permissions, and an unlocked secure OS keyring are required. The full-home-map adapter still relies on Windows BlueStacks controls; this archive does not make BlueStacks or MEmu Windows binaries work on Linux, and it is not a headless emulator service.

This is a preview. Live emulator behavior, concurrent packet capture, RDP startup and end-to-end uploads require validation on your own machines before retiring older working copies.

### Rolling back this preview

This release adds scan choices to settings and upgrades run history to schema 2. Before migrating existing data, Assistant preserves `settings-before-scan-plans.json` on the first settings save and `history-v1-backup.sqlite3` before the history upgrade. Both live in the normal user-data directory and are not overwritten by later saves.

For rollback to a4 or earlier, stop Assistant and all bots, preserve a separate copy of the entire current user-data directory (including any SQLite WAL files), reinstall the previous version, and restore those pre-update files as `settings.json` and `history.sqlite3` in a clean copy of the data directory. Do not mix an older database with newer `-wal`/`-shm` files. Runs recorded by a5 remain in the preserved newer history; they are not merged into the older schema. Credentials and captures need not be deleted.
