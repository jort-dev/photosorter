# AGENTS.md — Photosorter

Guidance for AI agents (and humans) working on this project. Keep this file up to date when something relevant changes.

## Workflow rules
- **Git:** this folder is a git repo. After every prompt/task, `git add -A` and `git commit` with a descriptive message. **No remote** for now — don't add one or push.
- `prompt.txt` holds the original product requirements. Read it before making product decisions.
- Update this file when architecture, conventions or decisions change.

## What it is
Photosorter: a local, offline, single-page tool to sort photos/videos into folders with one keypress each.
Output: a PowerShell/Bash script (sort or undo, move or copy) and/or a ZIP of the sorted files.

## Hard requirements (from prompt.txt)
- One self-contained file: `photosorter.html`. Plain HTML/CSS/JS, **no network requests**, any library must be inlined.
- White theme; accent colour only `#32a852`. Minimal visible text; details behind hover tooltips / menus.
- Desktop Chrome is the target browser.
- State survives a page refresh.
- Default folders/hotkeys: good `g`, bad `b`, other `o`.

## Files
- `photosorter.html` — the whole app (CSS in `<style>`, JS in one `<script>`, favicon inlined as a data-URI SVG).
- `favicon.svg` — standalone copy of the favicon (keep in sync with the inline one in the `<head>` and the `.brand` logo).
- `prompt.txt` — requirements. `AGENTS.md` — this file.

## Architecture (inside photosorter.html)
- **Storage:** file blobs in IndexedDB (`photosorter` DB, store `files`, records `{id, blob, meta}`).
  UI state in `localStorage['photosorter:v1']` (object `S`: order, meta, assign, folders, index, view, filter, history, root, muted, script options).
  On boot, IndexedDB is the source of truth: ids without a blob are dropped, orphan blobs are re-added.
- **Paths:** `meta.path` is relative to the folder the user picked/dropped (the root folder name is stripped and kept in `S.root`).
  The export scripts assume they run inside that folder.
- **Views:** `viewer` (one item + folder "dock") and `grid` (thumbnails, filter chips). **Escape** toggles between them (unless a menu or dialog is open).
  `S.index === S.order.length` is the "end card" (summary / export).
- **Grid interactions:** hover a tile and press a hotkey to sort it. **Hold** the hotkey (or Del) and sweep the mouse to "paint" every tile you pass (`paint` state, ended on keyup or window blur).
  While painting, tiles that drop out of the active filter only get the `.leaving` class; they're removed in `flushLeaving()` after the key is released, so the layout doesn't shift under the cursor.
  Hovering plays videos, and motion photos with a `live` badge, muted and looping. `motionOf(id)` finds the video part:
  an Apple Live Photo pair (same path stem, e.g. `IMG_1.JPG` + `IMG_1.MOV`), Google XMP (`MicroVideoOffset` / `Container:Item Semantic="MotionPhoto" Length`, counted from the end of the file), or a scan for Samsung's `MotionPhoto_Data` / an MP4 `ftyp` box.
- **Sorting:** `assign(id, folderId)` records undo history `{id, prev}` and advances. Undo = Backspace / Ctrl+Z.
- **Export:** `plan()` maps sorted items to `folder/name` and de-duplicates names (`a (2).jpg`).
  `buildScript({kind: sort|undo, mode: move|copy, lang: ps|sh})`. PowerShell uses .NET `[IO.File]` calls (no wildcard issues) and is downloaded with a UTF-8 BOM (PS 5.1 needs it for non-ASCII names).
  Scripts skip missing files and never overwrite. The undo script removes the folders it created once they're empty.
- **ZIP:** a hand-written store-only ZIP writer (`buildZip`) with UTF-8 names and Zip64 support for >4 GB. It uses `showSaveFilePicker` (streaming) when available, otherwise a blob download.
- **Instant next photo (important UX requirement):** `preloadAround()` keeps ready-to-show elements in `pre`
  (next 3 items + previous 1): images are created and `img.decode()`d off-screen, and videos are created with `preload=auto`. `renderStage()` swaps in the
  pre-built element (`takeMedia`) and parks the outgoing one for instant "back". Rules:
  - **No animations on the photo/video itself** when it changes (user's explicit request): no entry animation and no flying ghost. The only feedback is the pulse on the folder pill.
  - Measured with 6000×4000 JPEGs: keypress → next photo visible ≈ 40 ms (was ≈ 500 ms with ~18 blank frames).
    Measure visually with a CDP screencast (rAF timing doesn't show blank frames).
- **Thumbnails:** `createImageBitmap` resize → OffscreenCanvas → JPEG object URL, max 4 at a time, lazy via IntersectionObserver.

## Conventions
- Icons: inline SVG paths in the `ICONS` map; use `ic(name)` in JS or `<span data-icon="name">` in HTML.
- Tooltips: `data-tip="..."` attribute (add class `tip-up` to show above).
- Dialogs: native `<dialog>`; menus: native `popover`. The header has only grid/single, export (box with an up arrow) and `⋯`; adding files lives in the `⋯` menu (plus drag & drop).
- Folder dialog hotkey: a keycap button (`#folderKey`) with a pencil badge. Clicking it starts listening (green pulsing ring + caret + "Press any key…"). Escape cancels listening without closing the dialog. The value lives in `keyVal`.
- `data-icon` replaces its element with the SVG, so never put classes on it: wrap it in a span instead.
- App icon: thumbs-down, a photo, thumbs-up on a green rounded square. It's kept in sync in `favicon.svg`, the `<link rel=icon>` data URI and the `.brand` SVG.
- Keep the UI uncluttered: new features go behind the `⋯` menu, the export sheet, or a hover affordance.

## Testing
No build step. Open `photosorter.html` in Chrome.
For automated checks, use puppeteer-core with the local Chrome (`C:/Program Files/Google/Chrome/Application/chrome.exe`) from a scratch folder (not in this repo).
Previous runs checked: upload → sort with keys → undo → reload persistence → grid → export; the generated sort/undo scripts (move and copy, PowerShell and Bash) run against files with `'`, `[ ]` and `$` in their names; the ZIP validates with Python's `zipfile`.
Media test files: headless Chrome's MediaRecorder produces **empty MP4s**, so make test MP4s with ffmpeg (installed via winget), e.g. `ffmpeg -f lavfi -i testsrc2=size=320x240:rate=30:duration=2 -c:v libx264 -pix_fmt yuv420p clip.mp4`.
For a fake Google motion photo: JPEG + an APP1 XMP segment with `Container:Item Item:Semantic="MotionPhoto" Item:Length=<mp4 size>`, with the MP4 appended.
