# Changes since v0.5.18

The v0.5.29 public release combines the local development updates below. Versions v0.5.19–v0.5.28 are listed as development history, not a claim that separate public releases were published for each one.

| Version | Main changes |
| --- | --- |
| v0.5.19 | .NET 10, damaged-library recovery, safer notes handling, rotating backups and cross-process save protection; complete multi-extent claim results; safer isolated packaging tests. |
| v0.5.20 | High detail image sizing, same-year aerial mosaics, year comparison, point image-source details and brightness/contrast controls. |
| v0.5.21 | User-selected imagery storage and ceilings up to 50 GB; optional source-retaining copy and clearer storage failures. |
| v0.5.22 | Preserve geographic centre and ground scale when opening/closing map tools. |
| v0.5.23 | Optional Auto/10 m/5 m/1 m contours, opacity, elevation labels and a separate bounded cache. Fine coverage is not universal. |
| v0.5.24 | Geographic tile-based imagery caching, progressive drawing, overlapping-area reuse and cache/download counters. |
| v0.5.25 | Check aerial years at the panned browse centre without a claim; brightness/contrast survive restart. |
| v0.5.26 | Physical-display-pixel tile sampling, adaptive dense tiles and published source-detail notices; no zoom-limit increase. |
| v0.5.27 | Cached Balanced tiles bypass occupied High detail source jobs; unused requests are cancelled while shared requests remain. |
| v0.5.28 | Do not fetch hidden mixed backgrounds beneath opaque aerials; fill only visible gaps, with a distinct gap-filling status. |
| v0.5.29 | Optional official surface geology, adjustable transparency, visible-unit colour legend, live right-click descriptions and separate cache. |

## v0.5.29 checks and limits

- 110/110 packaged checks; isolated installer install/startup/shortcut/uninstall checks passed.
- Live Rubyvale geology sample: six units/six source colours, real image pixels and cached restart reuse. This does not establish coverage everywhere.
- Existing notes, saved claims, the claims library, imagery folder/ceiling and saved tone adjustments are retained. No cache clearing is needed for an upgrade.
- The installer is unsigned. Geological interpretation, contour interval and image pixels do not establish survey accuracy, access rights or gemstone occurrence.
- The browse-mode relative zoom limit is unchanged. An intermittent tile-loading stall was observed and recovered by changing zoom; no further fix was applied after this build.

See [latest release](https://github.com/joshg524/Gemfields-Claim-Viewer-Releases/releases/latest) for the installer and checksum.
