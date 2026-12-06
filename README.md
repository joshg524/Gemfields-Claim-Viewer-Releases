# Gemfields Claim Viewer

Gemfields Claim Viewer is an independent Windows desktop research application for looking up Queensland mining claims and mining leases, viewing them in map context, and keeping local research notes.

[Visit the Gemfields Claim Viewer website](https://gemfieldsviewer.app/)

## Download

**[download latest version](https://github.com/joshg524/Gemfields-Claim-Viewer-Releases/releases/latest)**

Current release: **v0.5.29** for 64-bit Windows.

- [Download the v0.5.29 Windows installer](https://github.com/joshg524/Gemfields-Claim-Viewer-Releases/releases/download/v0.5.29/GemfieldsClaimViewer-Setup-v0.5.29-win-x64.exe)
- [Release notes and assets](https://github.com/joshg524/Gemfields-Claim-Viewer-Releases/releases/tag/v0.5.29)
- [SHA-256 checksum file](https://github.com/joshg524/Gemfields-Claim-Viewer-Releases/releases/download/v0.5.29/GemfieldsClaimViewer-Setup-v0.5.29-win-x64.exe.sha256)

The self-contained installer includes the .NET 10 desktop runtime. It installs for the current Windows account without administrator rights. The installer is **unsigned**, so Windows may show an unknown-publisher or reputation warning.

## What's new since v0.5.18

- Safer local-data handling: damaged-library recovery, automatic notes backups and protection against unrelated notes being overwritten by another app copy.
- Improved imagery tools: same-year aerial mosaics, year comparison, image-source details, better display sampling and brightness/contrast adjustments that survive restarting.
- Imagery storage on a drive/folder of your choice, with a configurable ceiling up to **50 GB**.
- Tile-based imagery caching to reuse overlapping map coverage and report cached/downloaded tiles.
- Aerial-year checks at the map centre without first selecting a claim.
- Tool panels preserve the map's geographic centre and scale when opened or closed.
- Optional **10 m, 5 m and 1 m contours**, with Auto selection, opacity and elevation labels where source coverage permits.
- Specific quality-switch and hidden-background loading fixes; gap filling now requests background tiles only where needed.
- Optional **surface geology**, with transparency, a visible-unit legend and right-click unit descriptions.

See the [version-by-version changelog](docs/CHANGELOG.md).

## Verify the installer

Installer size: **49,098,232 bytes**. SHA-256:

`8A3642346FF2FB84D0449EF17A3E35B5381062F4FE3456905FD47E35B0BACC6E`

```powershell
Get-FileHash .\GemfieldsClaimViewer-Setup-v0.5.29-win-x64.exe -Algorithm SHA256
```

A matching checksum verifies file identity; it is not a code-signing certificate.

## What it does

- Looks up MC and ML authorities through configured Queensland Government spatial services.
- Opens maximized with current MC/ML boundaries ready to browse and public imagery when available. Enter an authority number to research a particular claim.
- Distinguishes current grants, applications and historical footprints. These are not tenure-at-imagery-date reconstructions.
- Provides interactive maps, road context, public imagery and optional fossicking, protected-area and indicative native-title/parcel layers.
- Provides optional contours and detailed surface geology. Their mapping dates and coverage are independent of the aerial imagery year.
- Keeps saved-claim bookmarks, notes and backups locally, with an optional user-selected imagery-cache folder.
- Includes a dated, bounded Gemfields claims-library snapshot. Use **UPDATE CLAIMS DATA** to check for a validated refresh.

For geology, tick **Surface geology** below the map, then expand **Geology settings and visible-unit legend**. Right-click a loaded geology pixel and choose **Surface geology here** for the unit description. Normal claim clicks are unchanged.

See [Installation](docs/INSTALLATION.md), [Technical overview](docs/TECHNICAL_README.md), [Privacy](PRIVACY.md), [Security](SECURITY.md) and the [Data-source register](docs/DATA_SOURCES.md).

## Important limitations and known issue

This is an independent research tool, not a Queensland Government application. It does not establish legal tenure status, land availability, surveyed boundaries or access rights. Geological mapping is not a map of sapphire-bearing wash or a guarantee of gemstones. Verify important information through current official channels.

Imagery availability and dates vary by location. More zoom cannot create detail absent from the original photography. The relative zoom cap is unchanged; browse mode can stop at a wider ground scale than a small-claim view. Cached viewed areas are not a complete offline imagery, contour or geology library; point identification needs internet.

An intermittent mixed-basemap tile-loading stall has been reported. Changing zoom recovered the observed view, but the root cause has not been confirmed and v0.5.29 does not contain a further fix for that incident. Keep existing cached imagery; clearing the cache is not the recommended first response.

## Release verification

The exact packaged v0.5.29 application passed **110/110 automated checks**, including seven focused surface-geology checks. A bounded live Rubyvale geology check returned six units, six official colour swatches, real map pixels and cached restart reuse. The isolated installer passed installation, startup, shortcut and uninstall checks. These checks do not guarantee every machine, network condition or locality.

## Application views from v0.5.16

These older screenshots illustrate the main views; they do not show the newer imagery, contour and geology controls.

### Full map

![Gemfields Claim Viewer full map with imagery and claim boundaries](media/app-full-map-v0516.jpg)

### Claim profile and boundary map

![Gemfields Claim Viewer claim profile beside a boundary map](media/app-claim-profile-v0516.jpg)

## Licence

The compiled application is available without charge for lawful research use under the [Gemfields Claim Viewer end-user licence](LICENSE.md). The development source remains private, and the licence does not permit redistribution, resale or repackaging. This public repository contains release binaries and documentation, not the development source.
