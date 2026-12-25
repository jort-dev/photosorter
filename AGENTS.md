# AGENTS.md — Photosorter

Guidance for AI agents (and humans) working on this project. Keep this file up to date when something relevant changes.

## Workflow rules
- **Git:** after every prompt/task, `git add -A`, `git commit` with a descriptive message, and `git push` (see below).
  Remote: GitHub `jort-dev/photosorter` (public), branch `main`, published with GitHub Pages at https://jort-dev.github.io/photosorter/ ("deploy from branch", `main` / root).
  **After every change: `git add -A`, `git commit`, then `git push`.** Pushing to `main` redeploys GitHub Pages automatically (the "deploy from branch" build runs on every push), so the live site follows within a minute or two.
- `index.html` only redirects to `photosorter.html`, so the Pages root URL opens the app. The app itself stays the single file `photosorter.html`.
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
- `README.md` — title, one line and the demo link (keep it that short).
- `index.html` — redirect to `photosorter.html` (for the GitHub Pages root URL).
- `favicon.svg` — standalone copy of the favicon (keep in sync with the inline one in the `<head>` and the `.brand` logo).
- `prompt.txt` — requirements. `AGENTS.md` — this file.

## Architecture (inside photosorter.html)
- **Storage:** IndexedDB `photosorter` (version 2): store `files` (records `{id, blob, meta}`) and store `thumbs` (`{id, blob}`, cached grid thumbnails).
  UI state in `localStorage['photosorter:v1']` (object `S`: order, meta, assign, folders, index, view, filter, history, root, sound, liveAlways, pairLive, hidden, script options, sort, seq).
- **Sort memory:** `localStorage['photosorter:memory']` maps `name|size|lastModified` → folder name. It's written by `remember()` on "Start over" and survives it.
  `addFiles()` → `offerRestore()` asks "Restore previous sorting?" when re-added files match, and recreates missing folders by name.
  On boot, IndexedDB is the source of truth: ids without a blob are dropped, orphan blobs are re-added.
- **Paths:** `meta.path` is relative to the folder the user picked/dropped (the root folder name is stripped and kept in `S.root`).
  The export scripts assume they run inside that folder.
- **Views:** `viewer` (one item + folder "dock") and `grid` (thumbnails, filter chips). **Escape** toggles between them (unless a menu or dialog is open).
  `S.index === S.order.length` is the "end card" (summary / export).
- **Clear sorting** (⋯ menu): it unassigns everything but keeps the files and folders. It pushes one batch history entry, `{all: {...S.assign}}`, so a single Undo restores it all.
- **Export script platforms:** the language toggle is labelled by OS, "Windows" (PowerShell .ps1) and "Mac / Linux" (Bash .sh), and the run hint starts with the OS.
- **Live photos in the viewer:** when `motionOf(id)` finds a motion part, an Apple-style **LIVE** badge (`#liveBadge`: concentric-circle icon plus "LIVE" on a dark frosted pill) sits in the photo's top-right corner.
  `#liveBox` is laid over the scaled `<img>` by measuring it (`layoutLive()`). A ResizeObserver watches the stage **and the current img**, because the img can still be 0×0 (not loaded) when the badge is set up, e.g. right after clicking a tile in the grid and holds the motion `<video>`.
  Hovering the badge plays it, looping, with sound only if `S.sound`, and a muted fallback. Clicking toggles `S.liveAlways` (persisted), which autoplays every live photo when it's shown.
  The badge turns Apple yellow `#ffd60a` while hovered or while always-play is on. It's paused in grid view. `preloadAround()` pre-detects the next photos so the badge shows at once.
- **Live Photo pairs** (⋯ → "Keep Live Photo videos with photo", `S.pairLive`, default on): `pairLivePhotos()` takes each `.MOV` that has a photo with the same path stem out of `S.order` into `S.hidden` (`movId → photoId`). It isn't shown, counted or sorted on its own.
  `plan()` adds it right after its photo, into the same folder, with the same base name (`IMG_1 (2).JPG` + `IMG_1 (2).MOV`). So the scripts, the undo script and the ZIP all move it along.
  Turning the option off puts the MOVs back into the list in their photo's folder. Turning it on again lets a separately sorted MOV give its folder to an unsorted photo.
  It runs on boot, after `addFiles()`, and on toggle. `livePair()` searches all of `S.meta`, so hidden MOVs still drive the LIVE badge.
- **Order:** `S.order` is always kept sorted by `S.sort = {by, dir}`, so the viewer, grid and everything else just follow `S.order`. `sortOrder()` re-sorts it in place and keeps `S.index` on the same item.
  It runs on boot, after `addFiles()` (new files slot into place), and on `setSort()`.
  The options (`SORTS`) are: name (natural, like Explorer: `Intl.Collator` numeric and case-insensitive on `meta.path`), date taken, date modified, size, type (photos before videos, then extension), and order added (`meta.n`, from the `S.seq` counter).
  Ties are broken by name, then by `meta.n`.
  Date taken is `meta.taken`, read once by `readDates()` and only when that sort is used. For JPEGs it comes from EXIF DateTimeOriginal → DateTimeDigitized → IFD0 DateTime, parsed as local time. For MP4/MOV it's the `mvhd` creation time; the reader walks the top-level box headers, so `moov` can be at the start or the end of the file. If neither is found it's `null`, and the file's modified date is used.
  UI: the sort button at the right of the filter bar and "Order" in the ⋯ menu both open the `#sortMenu` popover (`p._anchor` sets where it's positioned).
- **Filter bar** (`#filters`, a direct child of `<main>`, row 1): chips All / Unsorted / each folder, plus the order button. It's shown **only in the grid** (the user asked to remove it from the single view again), and built by `renderFilters()` (called from `renderChrome()`/`renderGrid()`; rebuilt only when the folders, filter or sort change, otherwise only the counts are patched).
  A filter chosen in the grid still applies in the single view: `inFilter(id)` and `stepIdx(from, dir)` make arrows, Home/End, the nav buttons and the auto-advance after sorting skip items outside the filter (past the last match → end card). `setFilter()` jumps to the nearest matching item if the current one doesn't match (from the end card: the first match).
- **Logo** (`#brand`, top left): back to the single view with filter "All".
- **Several folders per hotkey:** folders may share a key (the folder dialog allows it and shows "Also goes to …"). `S.assign[id]` is then an **array** of folder ids (a plain id for one folder). Always read it through `fidsOf()` / `foldersOf()` / `folderOf()` (first folder), write through `assign(id, target)` with `packT()`, compare with `sameT()`. `targetOf(folder)` = every folder with that folder's key; a hotkey **and** a dock-pill click use it. Counts count the item in each folder; grid badges show "good + other"; sort memory stores a name array.
  Export: `plan()` emits one item per folder, the last folder flagged `last`. Copy mode copies to every folder. Move mode copies to all but the last folder and moves into the last (copies first, while the original still exists). Each script line has an op, `c` or `m` (`$it[2]` in PowerShell, function `c`/`m` in Bash). Undo deletes the `c` copies and moves the `m` files back, then removes empty folders. The ZIP holds a copy in every folder. Verified by running all 8 scripts (sort/undo × move/copy × ps/sh) for real.
  Start screen: one demo round per key; a copy of the photo flies to every folder of that key.
- **Destructive actions are red:** Clear sorting and Start over in the ⋯ menu (`.danger`), and the confirm button of destructive dialogs (`confirmBox(…, {danger: true})` → `.btn-red`). The restore prompt after re-adding files has **Restore** and a red **Delete** (`{no: 'Delete', noDanger: true}`; Delete forgets that sort memory so it's not offered again).
- **Export dialog** (centered `<dialog>`, not a side sheet): summary line, then the ZIP card first ("Download your sorted photos": a ZIP with a folder per category holding copies), then a `<details id="scriptSec">` "Or sort the original files with a script", collapsed by default and remembered in `S.scriptOpen`. Inside: why the script is better (in place, faster, no extra space, never overwrites) and how Undo works; Action / Files / Computer segments; a description of the chosen combination (`SCRIPT_WHAT`); numbered steps (download, put it in the folder, run command); the script itself behind "Show script".
- **Mobile** (desktop stays the priority): one `@media (max-width:700px)` block plus `@media (hover:none)`. Logo only in the header, no nav arrows (swipe left/right on the viewer instead), a horizontally scrolling dock (long-press a pill to edit it), smaller grid tiles, no mini keyboard on the start screen, a full-width export dialog, no hover tooltips. On touch screens the start text says "Tap a folder" instead of "Press a folder's key".
- **Filename** (`#caption`): always visible **below** the photo (row 2 of `#viewer`), not over it: path, then position within the filter and size.
- **Grid interactions:** hover a tile and press a hotkey to sort it. **Hold** the hotkey (or Del) and sweep the mouse to "paint" every tile you pass (`paint` state, ended on keyup or window blur).
  While painting, tiles that drop out of the active filter only get the `.leaving` class; they're removed in `flushLeaving()` after the key is released, so the layout doesn't shift under the cursor.
  Hovering plays videos, and motion photos with a `live` badge, muted and looping. `motionOf(id)` finds the video part:
  an Apple Live Photo pair (same path stem, e.g. `IMG_1.JPG` + `IMG_1.MOV`), Google XMP (`MicroVideoOffset` / `Container:Item Semantic="MotionPhoto" Length`, counted from the end of the file), or Samsung's SEF trailer (`SEFH`…`SEFT` directory → `MotionPhoto_Data` block).
  **Performance rule:** detection reads only small byte ranges. A full-file scan is allowed only if XMP explicitly says `MotionPhoto="1"`/`MicroVideo="1"` with no usable offset
  (Pixel stills carry `MotionPhoto="0"`, and many Samsung photos have a SEF trailer: scanning those made the grid slow). Badge detection is queued (`pumpMotion`) and only runs when no thumbnails are waiting.
- **Video sound:** `S.sound`, **saved** (off by default). It's switched with ⋯ → "Play video sound" or a video's own volume control. After a refresh Chrome blocks sound until the first click/keypress, so `playStageVideo()` starts muted and unmutes at that first interaction.
  The app's own (un)mutes are counted in `v._forced` (a counter, not a boolean: several volumechange events can be queued, including the one from creating the element muted), so only real user changes update `S.sound`.
- **Video controls vs hotkeys:** Chrome's built-in controls (seek bar, mute, volume) keep keyboard focus after a click and then **swallow key presses completely**: no keydown reaches the page, not even in the capture phase. So a `focusin` listener blurs any `<video>` right after it gets focus. The main keydown handler also runs in the capture phase and blurs a focused video. To test: the clip needs an audio track, otherwise Chrome disables the mute button (`ffmpeg ... -f lavfi -i sine=frequency=440:duration=3 ... -c:a aac`).
- **⋯ menu layout:** Add, Add, Order │ Undo, Shortcuts, About │ settings section (`.opt` check items: "Keep Live Photo videos with photo", "Play video sound") │ Clear sorting, Start over. Each section is just a `<hr>` divider, with no header.
  `setView('grid')` pauses the viewer video. Grid hover previews are always muted.
- **Sorting:** `assign(id, folderId)` records undo history `{id, prev}` and advances. Undo = Backspace / Ctrl+Z.
- **Export:** `plan()` maps sorted items to `folder/name` and de-duplicates names (`a (2).jpg`).
  `buildScript({kind: sort|undo, mode: move|copy, lang: ps|sh})`. PowerShell uses .NET `[IO.File]` calls (no wildcard issues) and is downloaded with a UTF-8 BOM (PS 5.1 needs it for non-ASCII names).
  Scripts skip missing files and never overwrite. The undo script removes the folders it created once they're empty.
- **ZIP:** a hand-written store-only, **single-pass** writer (`writeZip(entries, sink, onProgress)`) with UTF-8 names, data descriptors (flag bit 3: the CRC is written after the data) and Zip64 for >4 GB.
  With `showSaveFilePicker`, it streams into the chosen file (Chrome shows it as 0 KB until `close()`). Without it, `sink.keepBlobs` collects the original Blobs and downloads one Blob.
  Progress appears in the toast and the export sheet. (The old version read every file twice — a CRC pass, then the write — which looked like a 0 KB file and "zipping again".)
- **Instant next photo (important UX requirement):** `preloadAround()` keeps ready-to-show elements in `pre`
  (next 3 items + previous 1): images are created and `img.decode()`d off-screen, and videos are created with `preload=auto`. `renderStage()` swaps in the
  pre-built element (`takeMedia`) and parks the outgoing one for instant "back". Rules:
  - **No animations on the photo/video itself** when it changes (user's explicit request): no entry animation and no flying ghost. The only feedback is the pulse on the folder pill.
  - Measured with 6000×4000 JPEGs: keypress → next photo visible ≈ 40 ms (was ≈ 500 ms with ~18 blank frames).
    Measure visually with a CDP screencast (rAF timing doesn't show blank frames).
- **Thumbnails:** lazy via IntersectionObserver.
  First `exifThumb()` (the JPEG's embedded EXIF preview, rotated with `.rot3/.rot6/.rot8`) shows instantly. Then `makeThumb()`: IndexedDB `thumbs` cache, or `createImageBitmap` resize → JPEG (saved to the cache).
  It runs up to `TQ_MAX` (4–8) at a time. Benchmark (48 × 3000×2000): phone-like photos ≈ 85 ms instead of 1.1 s; reopening after a reload ≈ 12 ms instead of 0.8 s.

## Conventions
- Icons: inline SVG paths in the `ICONS` map; use `ic(name)` in JS or `<span data-icon="name">` in HTML.
- Tooltips: `data-tip="..."` attribute (add class `tip-up` to show above).
- Dialogs: native `<dialog>`; menus: native `popover`. Header: logo | grid/single toggle + progress (centre) | export (box with an up arrow) + `⋯`. Adding files lives in the `⋯` menu (plus drag & drop).
- Start screen: the illustration **is** the folder configuration. `renderStart()` draws every folder as a clickable box (hover → pencil; click → edit dialog) plus a dashed "+" box.
  `startArt()` loops a photo card (WAAPI, positions measured live) into each folder in turn, so it adapts to any number of folders. It stops when items are added.
  The whole demo sits in a framed panel (`.art`: light background, border, radius 20). That keeps it apart from the headline and text below, which have about 50 px of space above them. Folder boxes are white inside the panel. The user doesn't want a "try it" caption.
  Next to the card is a **mini keyboard**, drawn by `renderMiniKeyboard()`. It's kept quiet: no plate, and the other keys are faint dots (`#dadee1`) that only hint at the QWERTY layout. After a photo lands, the folder must **not** flash or change colour: `.hit` has no styling. Only the folder hotkeys are real, labelled, clickable keys at their actual positions; the number row is shown only when a digit is bound, and unmapped keys are appended to the bottom row.
  Each round: the target's mini key goes straight to fully pressed (`.press`; there's deliberately no half-pressed or highlighted stage first) and the folder's own key lights up. Both keys light up and go out at the **same moment** (one timer in `launch()` clears `.press` and the folder's `.armed` together). Then the photo card flies into the folder box. The sent photo flies as a clone (`.flying`, `launch()`), so the next photo can **visibly arrive** while it flies: `enter()` slides it in from the left (translateX -56px → 0, fading in) between 350 and 800 ms after the launch. A photo must never just "already be there". The clone has z-index 5, so it stays on top. Up to 2 photos are on screen in the demo, and more if the user presses keys quickly. Pace: **2.6 s per photo**, like the original (the user asked for this). Launch at 0, the next photo slides in, the key goes down at 2150 ms and the next launch is at 2600. Flight 750 ms.
  The demo loops on its own only until the first **keypress** anywhere (`artAuto`, cleared by a capture-phase keydown listener). Mouse clicks don't stop it. After that the card waits, and a round runs only on a folder keypress or a mini-key click. `render()` wakes an idle loop so it exits when files are added.
  Pressing a folder key on the start screen, or clicking a mini key, calls `artPress()`. Photos already in flight keep going. The waiting card shows at once and flies to the pressed folder: about 10 ms to start, 0.42 s to land.
- Dialogs close on a backdrop click only if nothing changed: `dirty[dialogId]()` (the folder dialog compares name+key with `folderInitial` and counts "listening" as dirty).
  Dirtiness is captured on **pointerdown** (the press blurs the hotkey field and ends listening). The press must also *start* on the backdrop, so a text selection dragged outside doesn't close it. A dirty dialog gives a small shake instead.
- Folder dialog hotkey: a keycap button (`#folderKey`) with a pencil badge. Clicking it starts listening (green pulsing ring + caret + "Press any key…"; no hint text otherwise). Escape cancels listening without closing the dialog. The value lives in `keyVal`.
- `data-icon` replaces its element with the SVG, so never put classes on it: wrap it in a span instead.
- ⋯ menu → **About** (`#aboutDlg`): the user's own text (developer, why the app exists, donation line) a "Source code: GitHub" link (https://github.com/jort-dev/photosorter), a "First handmade version, without AI" link (https://github.com/jort-dev/snapsort), plus a Bitcoin address with a copy button and a Ko-fi link, taken from https://jort-dev.github.io/snapsort/. Deliberately **no PayPal**.
- On the start screen the ⋯ menu is visible but shows only Add, Shortcuts and About. Items marked `.full` (Order, Undo, Clear sorting, Start over and their divider) are hidden while there are no files.
- App icon: the user's "photo-pick" design, two tilted photo cards (an ✕ on the back one, a ✓ and a landscape on the front one) in solid `#32a852` on a transparent background. It's kept in sync in `favicon.svg` (the source), the `<link rel=icon>` data URI and the `.brand` SVG.
- Keep the UI uncluttered: new features go behind the `⋯` menu, the export sheet, or a hover affordance.

## Testing
No build step. Open `photosorter.html` in Chrome.
For automated checks, use puppeteer-core with the local Chrome (`C:/Program Files/Google/Chrome/Application/chrome.exe`) from a scratch folder (not in this repo).
Previous runs checked: upload → sort with keys → undo → reload persistence → grid → export; the generated sort/undo scripts (move and copy, PowerShell and Bash) run against files with `'`, `[ ]` and `$` in their names; the ZIP validates with Python's `zipfile`.
Media test files: headless Chrome's MediaRecorder produces **empty MP4s**, so make test MP4s with ffmpeg (installed via winget), e.g. `ffmpeg -f lavfi -i testsrc2=size=320x240:rate=30:duration=2 -c:v libx264 -pix_fmt yuv420p clip.mp4`.
Test-file recipes live in the test scripts. To fake an EXIF thumbnail: an APP1 `Exif\0\0` TIFF with IFD0 (0x0112 orientation) and IFD1 (0x0201/0x0202 → the thumb JPEG). To fake a Samsung motion photo: the JPEG, then the block `[u16 0][u16 type][u32 nameLen]"MotionPhoto_Data"<mp4>`, then `SEFH` dir `[ver][count][u16 0][u16 type][u32 offsetBackFromSEFH][u32 len]`, then `[u32 dirSize]"SEFT"`.
To validate ZIPs, use Python `zipfile` and the OPFS trick (mock `showSaveFilePicker` to return an OPFS file handle; this needs http://, not file://).
Fake EXIF dates: IFD0 tag 0x8769 → Exif IFD with 0x9003 (ASCII `YYYY:MM:DD HH:MM:SS\0`). Video dates: `ffmpeg -i clip.mp4 -c copy [-movflags +faststart] -metadata creation_time=2021-05-01T10:00:00Z out.mp4`.
For a fake Google motion photo: JPEG + an APP1 XMP segment with `Container:Item Item:Semantic="MotionPhoto" Item:Length=<mp4 size>`, with the MP4 appended.
