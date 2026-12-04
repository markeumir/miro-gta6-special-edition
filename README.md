# MiRo GTA 6 Special Edition v1.9

**All-in-One Story Walkthrough & Completion Edition** — unofficial independent companion by MiRo Digital Tools.

## Release scope

Illustrated 12-module navigation: two-column mobile grid and four-column desktop grid. The menu opens on Dashboard and collapses in other modules; expand Explore modules to navigate. All thumbnails use locally stored original generated artwork, scaled without cropping into uniform 4:3 cells; the two wider images are padded rather than cut off. Artwork contains illustrative sample statistics, not actual progress or performance claims. Visible duplicate module labels are removed; screen-reader names and the current-module summary are preserved. A single WebP sprite is cached offline and embedded in each standalone edition. This release adds visual navigation only; no new gameplay claims or research.


Fresh sessions start at Prologue with zero personal progress. Returning sessions retain the existing local storage key and JSON format. Story Walkthrough follows the selected current chapter on launch; the Chapter 3 cache shortcut only displays when browsing Chapter 3. Refresh App checks for PWA updates and reloads without clearing personal data. Reset browsing filters clears transient searches, filters and expanded task cards and returns to Dashboard, without changing saved chapter, notes, completion or planning settings. Numbered source links use Link #01, Link #02, etc.; URLs and source numbers are unchanged. Existing support artwork and donation links are unchanged.

## Install and preserve progress

Open https://gta6.markeumir.xyz/ via HTTPS. Install via browser menu where supported. Export JSON periodically in Notes & backup; local storage is origin-specific. Never clear site data simply to update. The Reset all progress command is destructive and requires confirmation. External guides, maps and payment services require internet.

## Hosting

Publish only the PWA distribution files to markeumir/miro-gta6-special-edition main. Preserve CNAME, manifest identity and app icons. Keep the Developer Edition and recovery package private.

## QA

See private QA results for actual test evidence. Protected HTML encoding is reversible. No change to gameplay claims or research.

## v1.9 • gameplay and completion
16 illustrated modules. Four new full-art cards, 35 original completion counters with estimated weighting, 55 reported PS5 trophies with spoiler controls, side activity tracker, searchable gameplay/cheat reference, garage planner and personal collection comparison. New source summaries reviewed 2026-12-01, game build unverified. New tracking fields are optional in old JSON backups. All gameplay IDs, original assets and storage key retained. External source pages may change; verify against your game.

### v1.9 uniform artwork refinement
Owner-approved replacement sheet for the original 12 cards, cropped at sheet gutters only and proportionally fitted on a dark 4:3 backing. Four new v1.9 cards, game data and navigation code unchanged. Cache revision `1.9-uniform-tiles-r2`.

## v1.9 UI refinement (cache 1.9-ui-fix-r3)

- Startup splash displays v1.9; its runtime label follows the document title.
- Current module has a persistent white/cyan outline and glow, independent of hover or focus; the artwork, navigation and saved progress are unchanged.
- No gameplay content, support artwork, storage schema or module artwork changes.

## v1.9 navigation refinement R4 (revised candidate)

- Supersedes the unpublished persistent-glow R4 proposal: all 16 cards have the same neutral resting border. White/cyan glow is temporary press feedback only; keyboard focus remains visible. Startup focus moves to the menu summary rather than the Dashboard card.
- Selection opens the module immediately with the original menu behavior. The existing pink module name identifies the current page; accessible aria-current remains synchronized.
- No gameplay content, artwork, support assets, saved progress, storage keys or PWA identity changes.
- Cache revision `1.9-nav-fix-r4`. Candidate not published; owner-device confirmation remains required.
