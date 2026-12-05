# Rallyara Assistant preview

Rallyara Assistant runs the Last Asylum packet scanner from one desktop application with saved bot profiles, emulator discovery, delayed startup and automatic Rallyara delivery. Evony support and additional alliance tools are planned, not included in this preview.

Download installers and release notes from:
https://github.com/madtechservices/rallyara-assistant-releases/releases

The application source repository remains private. This public repository distributes installers and documentation only. Packaged Python bytecode is not a guarantee against inspection or reverse engineering.

## Windows setup

1. Download the Windows x64 setup executable from the release page. This preview is unsigned; only proceed if you trust the publisher and the exact release source. Windows may show an unknown-publisher or SmartScreen notice.
2. Keep your existing working scanner until the installed app completes a real scan, sends accepted observations to Rallyara, and successfully reopens with its saved profiles.
3. Install for your Windows user. Python is included. Existing BlueStacks/MEmu with the game installed, ADB access, Wireshark `dumpcap` with Npcap/capture permission, and Tesseract with English language data remain prerequisites.
4. Open **Connection**, save the correct Rallyara environment and site address, then import the appropriate controller-key JSON for this computer (`key_id` and `secret`). The key needs `meta:read`, `metadata:read`, `observations:write`, and grants for every selected server with collection enabled. Keep the key private. **Test connection** verifies environment and metadata access; confirm a real processed upload to prove write access.
5. In **Bots**, choose **Find devices & adapters**, then **Add bot**. Select the Android instance, confirm its native player ID/home server and choose an adapter. **Automatic** works when one suitable adapter is unambiguous; otherwise select it explicitly.
6. Select the saved bot, choose **Check setup**, then **Start selected** in the toolbar above the list. **Stop selected** is beside it. Start with a home-map scan on the known working BlueStacks instance. Bookmark visits collect the visited area of selected servers; they do not claim exhaustive remote-server coverage.
7. Open **History** for per-bot run outcomes, duration, observed player counts and upload receipt counts. Select a run to see upload state and errors; the bot filter includes removed profiles. Unknown values show a dash. Repeat sightings count again across runs; accepted upload counts are observations accepted by Rallyara, not necessarily newly discovered players.
8. History begins with version 0.1.0a2; earlier scans are not backfilled. Saved history survives app restarts, upgrades and profile removal. Use **Troubleshooting** for the live diagnostic log.

The full-home-map BlueStacks route also needs the existing centered Zoom control bound to **Numpad Subtract**, the correct instance window title and no unrelated host input during navigation.

Supported navigation resolutions are 1080×1920 and 2160×3840. Discovering an emulator does not guarantee its screen layout is calibrated. Player facts come from packets; Tesseract remains necessary for existing navigation/menu checks.

## Delayed launch and recovery

Enable emulator launch and select a countdown/game delay when needed. The optional RDP-disconnect wait lets you press Start, disconnect without signing out, then reconnect after the instance opens. This depends on the Windows host's graphics/session configuration.

Troubleshooting previews affected BlueStacks processes before recovery. Stop other Assistant bots first and review the confirmation. Recovery does not delete Android instances or their data.

## Updates

The app checks the public release feed on startup. Installed previews can receive later previews; stable installs only receive stable releases. **View releases / manual installation** opens the trusted public release page at any time.

Downloads offered by the app are checked against GitHub's SHA-256 digest. That integrity check is not a Windows publisher signature. In-app installer execution stays disabled until a trusted release-signing certificate is configured. For this unsigned preview, stop all bots, close Assistant and run the downloaded setup executable manually. Do not run a download whose checksum failed.

Profiles and captures are stored separately under `%LOCALAPPDATA%\RallyaraAssistant` and survive upgrades/uninstall. Never copy encrypted credentials between Windows computers; import a suitable key on each computer. Keep the previous tested installer and a settings backup for rollback.

## Linux

The x64 Linux archive includes the application runtime. Extract it into a new version directory and run `RallyaraAssistant`. An interactive desktop, existing ADB/capture dependencies with capture permissions, and an unlocked secure OS keyring are required. The full-home-map adapter still relies on Windows BlueStacks controls; this archive does not make BlueStacks or MEmu Windows binaries work on Linux, and it is not a headless emulator service.

This is a preview. Live emulator behavior, concurrent packet capture, RDP startup and end-to-end uploads require validation on your own machines before retiring older working copies.
