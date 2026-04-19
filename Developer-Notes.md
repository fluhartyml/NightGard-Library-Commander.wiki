# Developer Notes

Synced from `NightGard_Library_Commander_DeveloperNotes.swift`. Source of truth is the Swift file.

## Mission

An Apple Music library organization tool for people whose library has grown messy over the years — missing metadata, orphan playlists, uploaded-but-unmatched tracks, duplicates. The app cleans at the LIBRARY level (MusicKit + AppleScript-on-macOS), never by moving physical audio files. That's NightGard Commander's job (its sibling, same family, file-level focus).

Reference audit of the starting library (2026-04-18):

- 27,255 tracks, 45 playlists
- 5,460 missing artist, 8,428 missing album, 7,226 missing genre
- 11,247 matched, 3,122 subscription, 969 purchased, 6,651 uploaded
- ~5,250 in problem cloud status (error/no longer available)

## v1.0 roadmap — "Four Panes"

- [ ] Rip Xcode SwiftData scaffold (Item.swift, addItem template) — **done**
- [x] NavigationSplitView shell with four-pane sidebar
- [x] Playlists pane (list, bulk delete, rename, 20-char emphasis)
- [ ] Library pane
  - [x] Filter to uploaded + problem-state tracks via AppleScript
  - [x] Apple Music Scan: iTunes Search + writeback + copy/delete + re-import
  - [ ] Shazam Scan (port from NightGard Commander)
- [x] Playlist Locker (ported from TngrnGrvWr)
- [x] Stats pane (live library health dashboard)
- [x] User-picked working folder with security-scoped bookmark
- [x] Three-state folder lifecycle: Holding / Cleaned / Quarantine
- [x] Footer status bar
- [x] Auto-recreate working folder if user deletes it (drive still mounted)

## v1.1 deferred

- [ ] Shazam queue (port ShazamService + ShazamQueue + ShazamScannedDatabase)
- [ ] Duplicate finder
- [ ] macOS AppleScript metadata-edit mode (in-place artist/album/genre fixes)
- [ ] Playlist locker restore across accounts (M3U → new Apple Music playlist)
- [ ] Batched iCloud download (chunks for users on small SSDs)

## Working folder (Holding + Quarantine + Cleaned)

On first Apple Music Scan the app prompts via NSOpenPanel to choose a "working folder." Sandbox saves a security-scoped bookmark so subsequent launches don't re-prompt. Inside that folder, the app creates:

```
<picked>/NightGard Library Commander/
  YYYY-MM-DD HHmm/
    Holding/       Temporary: audio files mid-scan
    Cleaned/       Archive: files after successful re-import (user-deletable)
    Quarantine/    Final rest: tracks that failed both scans (manual review)
```

**State transitions:**

1. Matched track → copy to `Holding/`
2. Delete original track from Music library
3. After all candidates processed → create playlist "Cleaned NightGard Library Commander", re-import Holding/ files into it
4. Move files `Holding/` → `Cleaned/` (signals they're done and user-deletable)

Why ask instead of hard-coding ~/Downloads: the sandbox silently redirects standard paths (like Downloads) to the app's container. User-picked folders bypass this via security-scoped bookmarks — the user grants explicit access, and that access persists.

Reset paths:
- `UserDefaults.standard.removeObject(forKey: "mediaFolderBookmark")`
- or `LibraryService.forgetMediaFolder()`

## Architecture decisions

**Platform:** Universal — iOS, iPadOS, macOS (native SwiftUI, not Catalyst). Rationale: macOS native build gets AppleScript for in-place metadata editing; iOS/iPadOS get MusicKit-only feature set. `#if os(macOS)` guards the AppleScript paths.

**CloudKit:** enabled at project creation (automatic container provisioning). SwiftData models must use optionals/defaults per CloudKit rules. Use for: cross-device "reviewed tracks" queue, flagged-playlist staging. Don't store MusicKit library data in SwiftData — query live, cache in memory.

**Storage:** SwiftData for app-side state only. Apple Music library is the source of truth for tracks/playlists — always queried via MusicKit.

**File format:** M3U (Extended M3U) for playlist backups, same format used in TngrnGrvWr. Includes `#EXT-APPLE-ID` per track so restore works. Written to `iCloud Drive/Documents/Playlist Locker/YYYY MMM DD Backup.AppleMusic/`.

**No CryoKit:** this app has no radio stations or weather widget. Per diamond rule, CryoKit is untouched.

## Apple Music Scan workflow (production)

Per candidate track:

1. AppleScript `location` check → if empty (iCloud-only), track goes to "Needs download" bucket and is skipped for this pass.
2. iTunes Search API call (`https://itunes.apple.com/search?term=<artist title>&entity=song&limit=1`). Throttled to ~3 req/sec.
3. Trust gate: artist+title from Apple must fuzzy-match the search query (substring or ≥60% shared tokens). Rejects tracks with catastrophically wrong top hits.
4. If trusted: AppleScript writes Apple's canonical artist/title/album/genre/year onto the live library track. Clears comment and grouping fields (strips ripper/encoder cruft).
5. AppleScript queries the track's `location`, copies the file to `Holding/` with canonical filename `{Artist} {Album} {Title}.<ext>`.
6. AppleScript deletes the original from the Music library.

Post-scan:

7. Create (or reuse) playlist "Cleaned NightGard Library Commander".
8. For each file in `Holding/`, AppleScript `add POSIX file to playlist`.
9. Move files `Holding/` → `Cleaned/` — signals that the re-import completed and the user may delete Cleaned contents once Apple's own matching has relocated them to Music's media folder.

## Shazam Scan (pending)

Operates on the residue left after Apple Music Scan finishes. For each track:

1. AppleScript `location` → file path
2. SHSession fingerprint → Apple Music ID
3. Chain to iTunes Search API with the ID → canonical metadata
4. Same copy + delete + re-import workflow as Apple Music Scan

**Rate-limit discipline (ported from NightGard Commander):**

- 2-second sleep between every Shazam call, successful or not
- 30-second cooldown on error 201 (rate limited)
- Persistent `ShazamScannedDatabase` prevents redundant calls
- `ShazamQueue` saves failures to UserDefaults for later retry

## Standing rules (Michael's preferences baked into this project)

- 18pt minimum font height (iPad readability standard)
- 100% black or 100% white contrast (no opacity tricks)
- Packages bare bones — no fonts or aesthetic control, app owns UI
- Auto-build after code changes, provide commit message unchased
- Sync DeveloperNotes to wiki Developer-Notes.md after every change
- Don't touch working code outside the task scope (ain't broke rule)

## GitHub

- Repo: https://github.com/fluhartyml/NightGard-Library-Commander (private)
- Wiki: https://github.com/fluhartyml/NightGard-Library-Commander/wiki
- Visibility: Private
- Branch: main
