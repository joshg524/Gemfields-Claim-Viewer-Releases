# Gemfields Claim Viewer v0.5.29 — technical overview

This is a Windows/WPF desktop research tool targeting .NET 10. The self-contained x64 installer includes desktop runtime 10.0.15. The public repository distributes binaries and documentation; development source remains private.

## Claims and local research

- MC/ML searches use configured official Queensland ArcGIS layers. Multiple published polygon extents for an authority are retained. Incomplete responses are not silently treated as complete.
- Current grants, applications and historical footprints are independent switches and are not tenure-at-photograph-date reconstructions. Claim selection/profile behaviour is retained across compact, full and detached maps.
- A bounded Gemfields library supports local queries inside its documented coverage. The bundled snapshot is dated 25 October 2026; installation retains a newer existing user library. Updates validate a complete replacement, not an unverified change-only feed.
- Notes/bookmarks, research caches and the library are separate stores. Notes have rotating valid backups and cross-process transaction protection. Two editors saving the same claim still use last-successful-save semantics, not automatic text merging.

## Imagery

Official Queensland aerial and mixed-basemap services remain the sources. The app offers public aerial years checked at the selected claim or, on request, visible map centre. A point's catalogue coverage does not establish full-view coverage. Same-year mosaics retain project identities and date uncertainty; mixed-date gap backgrounds may include 2017 satellite imagery and are labelled separately.

Fixed geographic tiles use the existing EPSG:4326 image exports. Standard cells export at 514 x 514 including gutters; adaptive dense cells export at 1026 x 1026. A view plans at most 64 cells per layer with two shared active source jobs. Cache keys distinguish sources, projects/years, mosaic policy and grid variants. Encoded/decoded shared memory and in-flight deduplication reduce repeated work. Fresh disk reads bypass the source-download queue.

Balanced planning targets physical display pixels; High detail adds sampling headroom where budgets permit. A below-map notice compares display scale with available published source-resolution metadata. It is not an optical sharpness or positional-accuracy guarantee. The relative zoom cap remains unchanged; starting from a regional browse view can limit close-up ground scale compared with a small-claim view.

Imagery tools includes aerial-year comparison, point-source details and display-only tone adjustments. Brightness/contrast persist locally; other view preferences are session-only. Closing tools preserves map centre/scale. Gap filling only requests background tiles for missing/transparent visible aerial coverage, and is suspended during comparison. No AI-generated enhancement or native-detail invention is used.

Imagery storage defaults to 500 MB and can use a dedicated selected-drive folder with a ceiling up to 50 GB. No region is preloaded. Freshness is seven days for mixed basemap and one year for dated aerial entries, with older matching fallback possible after source failure. Only retained visited source/grid levels may be available offline. Exact whole-view mode remains a compatibility option; upgrading does not clear old imagery.

### Known imagery issue

An intermittent mixed-basemap stall with a partially loaded tile view was reported in v0.5.29. A zoom change recovered the observed view. The root cause is not confirmed and no additional fix was applied after this build. Earlier quality-switch and hidden-background fixes should not be read as a guarantee against every network/storage stall.

## Contours and surface geology

Contours use the official Elevation/Contours service, with Auto/10 m/5 m/1 m choices, opacity and optional labels. Fine coverage varies; elevation interval is not accuracy. Surface geology uses only Detailed Geology layer 15, preserving source colours, hiding cartographic text labels and retaining actual returned image georeferencing. It does not substitute state or solid geology, add faults, determine access or map sapphire-bearing wash.

Geology's scrollable legend is outside the canvas. Right-click a loaded pixel for live unit symbol/name, dominant rock, age and description. Empty/transparent coverage, service errors, incomplete legends and old-cache fallback are labelled. Contour/geology dates are independent of imagery year. Their controls are shared across map views; source layers start off. Claim outlines remain above them.

Each overlay has a separate 128 MB exact-view cache, normally reused for 30 days, with integrity checks and labelled older fallback on source failure. They are not complete offline regional datasets; geology point queries require internet. See [Data sources](DATA_SOURCES.md).

## Verification and distribution

The exact packaged application passed 110/110 checks, including seven geology regressions covering actual pixels, opacity, shared settings, preserved camera, unchanged claim clicks, missing coverage, invalid responses, cache corruption and cancellation. A bounded live Rubyvale check returned six units with six official swatches and real PNG pixels; a saved provider restart made zero HTTP requests. Isolated setup tests passed install, startup, icon shortcuts and uninstall. These do not certify every device, network or map locality.

The installer is unsigned, 49,098,232 bytes. SHA-256:

`8A3642346FF2FB84D0449EF17A3E35B5381062F4FE3456905FD47E35B0BACC6E`

Use [latest release](https://github.com/joshg524/Gemfields-Claim-Viewer-Releases/releases/latest) and the [installation guide](INSTALLATION.md). No account/cloud/telemetry backend was introduced. Notes are not uploaded and remain unencrypted local files. See [Privacy](../PRIVACY.md), [Security](../SECURITY.md) and the [changelog](CHANGELOG.md).
