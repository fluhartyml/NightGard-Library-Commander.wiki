# NightGard Library Commander

![NightGard Library Commander](nightgard-library-commander-hero.png)

**Version 1.0 (pre-release)** | Apple Music library organization for macOS, iOS, iPadOS

Library Commander cleans up a messy Apple Music library — missing metadata, orphan playlists, uploaded-but-unmatched tracks, duplicates — at the library level. File-level file management stays with its sibling app, NightGard Commander.

## What it does

Library Commander works through Apple Music library entries as the organizing principle — surfacing which tracks need attention, pulling canonical metadata from the iTunes catalog, copying and re-importing the underlying audio files so Apple's own matching can assign proper Apple Music IDs:

- Surveys your library and reports cloud status, metadata gaps, and playlist sprawl.
- Runs an **Apple Music Scan** that queries the iTunes Search catalog for each uploaded or problem-state track, overwrites the metadata with Apple's canonical values, then copies + re-imports the file so Apple's own matching can finally assign a proper Apple Music ID.
- Defers to a **Shazam Scan** as the last resort for anything text search can't identify (port in progress from NightGard Commander).
- Quarantines tracks that neither scan can identify, so your library ends up containing only cleanly-identified entries.
- Backs up playlists as M3U snapshots to iCloud Drive (ported from TngrnGrvWr).

## Four-pane layout

- **Playlists** — list all user playlists, multi-select for bulk delete, double-click to rename. First-20-character emphasis shows the truncation point most music apps use.
- **Library** — list of tracks missing an Apple Music ID (uploaded + problem state). Apple Music Scan and Shazam Scan operate from here.
- **Playlist Locker** — one-tap backup of all library playlists to iCloud Drive as M3U files.
- **Stats** — live library health dashboard (track count, cloud status breakdown, metadata gaps), with a click-through to the Library pane.

## Current status

Pre-release — under active development. Currently functional: Stats, Playlists (list + rename + bulk delete), Library track listing, Playlist Locker backup, Apple Music Scan end-to-end (iTunes Search + writeback + holding folder + re-import). Shazam Scan button is wired but disabled pending port from NightGard Commander.

## Related projects

- **[NightGard Commander](https://github.com/fluhartyml/NightGard-Commander)** — Sibling app. Two-pane file manager for physical audio files, with Shazam + ID3 tag writing. File-level cleanup. Use BEFORE importing messy files to Music.app; Library Commander handles what lives in the library afterward.
- **TngrnGrvWr** — Source of the ported PlaylistLockerService.

## Project info

- Repo: https://github.com/fluhartyml/NightGard-Library-Commander (private)
- License: GPL v3 — Share and share alike, attribution required
- Platforms: macOS, iOS, iPadOS (universal SwiftUI target; macOS gets AppleScript-backed features)
