# Privacy — Gemfields Claim Viewer v0.5.29

## Local storage

The app stores cached research, its bounded claims library, saved-claim bookmarks, notes, automatic notes backups and display/storage preferences under `%LOCALAPPDATA%\QueenslandMiningClaimResearch`.

Viewed imagery uses the default `imagery-cache` subfolder or the dedicated imagery folder you select on another drive. Contours and geology have separate bounded local caches. Changing an imagery folder does not move saved notes or the claims library.

Saved notes and backups are local, unencrypted files. The app does not upload saved notes. Uninstalling intentionally retains user data and any selected imagery folder. Back up important notes separately; cache cleanup and note removal are different actions.

## Network requests

The app may load public imagery at startup. Read-only requests to configured official services support claim searches/refreshes, imagery, aerial-year checks, source identification, roads, zones, contours and surface geology. They may include authority numbers, map extents and map coordinates being checked. Service operators receive ordinary request information such as IP address, request time and user agent. Source names and endpoints are in the [data-source register](docs/DATA_SOURCES.md).

Geology point details query the official source even if the displayed map is cached. Original geological mapping dates are independent of imagery capture dates. Opening an official report/viewer link uses the user's browser and that site's own policies.

## Accounts and telemetry

No accounts, Supabase backend, cloud synchronisation, payment integration or analytics/telemetry integration were added in the reviewed v0.5.29 source. Official public holder names, including application holders, remain displayed where returned; no name-redaction feature was added in this release.

This statement describes v0.5.29, reviewed for the 6 December 2026 public release. It must be reviewed if accounts, telemetry, cloud sync, payments or additional external services are introduced. Do not include private notes, personal information or credentials in public issue reports.
