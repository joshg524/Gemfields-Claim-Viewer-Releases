# Installing Gemfields Claim Viewer v0.5.29

## Requirements

- 64-bit Windows computer. Setup enforces Windows 10 build 17763 (version 1809) or later, including Windows 11; automated checks are not a guarantee of every Windows configuration.
- Allow at least 200 MB for the installed program, plus space for local data and your chosen imagery-cache ceiling. The published payload is approximately 149 MB before installation overhead.
- Internet for new official searches/refreshes, imagery, aerial-year checks, roads, zones, new contour/geology views and point identification.

The installer includes the .NET 10 desktop runtime. No separate .NET download or administrator rights are required.

## Download and install

1. Open [download latest version](https://github.com/joshg524/Gemfields-Claim-Viewer-Releases/releases/latest). For this release, download [`GemfieldsClaimViewer-Setup-v0.5.29-win-x64.exe`](https://github.com/joshg524/Gemfields-Claim-Viewer-Releases/releases/download/v0.5.29/GemfieldsClaimViewer-Setup-v0.5.29-win-x64.exe) under **Assets**.
2. Verify the installer SHA-256 against:

   `8A3642346FF2FB84D0449EF17A3E35B5381062F4FE3456905FD47E35B0BACC6E`

   ```powershell
   Get-FileHash .\GemfieldsClaimViewer-Setup-v0.5.29-win-x64.exe -Algorithm SHA256
   ```

   The matching [checksum file](https://github.com/joshg524/Gemfields-Claim-Viewer-Releases/releases/download/v0.5.29/GemfieldsClaimViewer-Setup-v0.5.29-win-x64.exe.sha256) is also available. The installer is 49,098,232 bytes.
3. Close running copies of Gemfields Claim Viewer before upgrading. Back up important notes first.
4. Run the installer and review Windows warnings. This release is **unsigned**; a matching hash verifies the file but does not establish a signed publisher identity. Do not change Windows security settings to install it.
5. Leave **Create a desktop shortcut** selected if wanted. The Start menu and desktop shortcuts use the embedded sapphire/map-pin icon.
6. Open the app and confirm **v0.5.29** in the title. Browse the map or enter an MC/ML number. The grey `MC or ML 00000` text is an example, not a search value.

## New map tools

- **Imagery tools:** select image quality, compare aerial years, adjust brightness/contrast and choose imagery storage. Brightness/contrast are saved across restarts.
- **Capture at map centre → Check aerial years here…:** checks public aerial years at the currently viewed centre without a selected claim. Panning does not automatically recheck the list.
- **Contours:** Auto, 10 m, 5 m or 1 m, where available. Expand Contour settings for opacity/labels.
- **Surface geology:** enable below the map, then expand **Geology settings and visible-unit legend**. Right-click a loaded geology pixel → **Surface geology here** for live unit information.

Geology and contours are off by default. Fine contours and detailed geology are not available everywhere. They do not determine legal access, survey accuracy or gemstone prospectivity.

## Existing data and caches

Saved claims, notes, automatic notes backups, research caches, preferences and the bounded claims library remain under:

`%LOCALAPPDATA%\QueenslandMiningClaimResearch`

Default imagery storage is its `imagery-cache` subfolder. **IMAGERY STORAGE / UP TO 50 GB** can select a dedicated folder on another drive. Its limit is a ceiling, not preallocated space or a bulk download. Close other app copies before changing storage. Optional copying retains originals; storage notices report unavailable drives.

Contours use a separate 128 MB `contour-cache`; geology uses a separate 128 MB `surface-geology-cache`. They store exact viewed overlays, not complete regional datasets. Saved notes are separate from these disposable map caches. Notes and backups are unencrypted local files; export an additional copy to another drive if important.

Installation, upgrade and uninstall retain user data. **Do not clear the existing imagery cache merely to upgrade.** The imagery clear/old-whole-view cleanup controls are separate, explicit actions and can reduce offline access to previously viewed areas.

## If imagery stops part-way

The map can show cached tiles while new ones are still being requested. An intermittent stall has been observed in v0.5.29; changing zoom recovered that view. Try a small zoom change first and note the cached/downloaded tile counter if it recurs. This is a workaround, not a confirmed fix. Do not post private notes or personal information in public bug reports.

## Uninstall and first-use reminder

Use **Windows Settings → Apps → Gemfields Claim Viewer → Uninstall**. User data and a separately chosen imagery folder are retained.

The bundled claims library is dated 25 October 2026 and covers a bounded Gemfields working area, not all Queensland. Existing newer user libraries are retained. Use **UPDATE CLAIMS DATA** for a validated refresh, and verify status and access through official Queensland Government channels.
