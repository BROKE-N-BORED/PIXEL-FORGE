# Pixel Forge changelog

## 0.89 — 2026-12-26

A new look for the whole program. The chrome is a warm
charcoal now, like workbench furniture, and orange is kept
for two jobs only: showing what is picked, and the one
live action on each tab. Graph paper lives only where
pixels are worked on, the preview panes and the picture
lists, and is gone from the side rails. Headings are plain
words in the normal text colour, disabled buttons are a
plain neutral grey, and the small print under each field
sits quieter. The empty Pixel art pane opens on a sample
sprite with its colours shown under it, labelled as a
sample, and your own work replaces it the moment you make
some. The side rail is a touch wider than before, so the
roomier buttons never clip at the edge. Two bits of motion are gone: the pop when a job
finished, and the lift when the mouse passed over a card.
Buttons still dip when pressed and a dropped frame still
settles into place. Dashes in the program's own wording
were swept out and replaced with plain punctuation.

Also includes the first-run checklist from the unshipped
v0.88 build.

## 0.88 — 2026-11-19

First run (task 95). A small checklist sits at the top of
the Image tab the first time Pixel Forge opens: import an
image, pixelize it, save or export it. Each step ticks
itself only when you have really done it, half-finished
progress is kept for next time, and when all three are
done the list goes away and never comes back. A
"Don't show this again" button hides it for good at any
point. The first image of the first run opens with the
Pencil already in hand, so you can draw straight away:
no tour, no wizard, the first minute is the tutorial.
Once the first run is over, nothing about the app is
different.

## 0.87 — 2026-11-19

Micro-interactions and spring motion (task 94). Buttons
dip to 0.97 while pressed and settle back on release.
Library cards and Prompt candidates lift 4 px under the
mouse. A frame dropped into a new spot in the Video strip
lands with a small spring. Picking an editor tool pops its
button. When a generation or an export finishes, the
result pops once: no popup, no sound, just a small moment
that says it landed. All motion is transform-only, under
300 ms, and interruptible; it never delays a click or
changes what any action does.

## 0.86 — 2026-11-18

Pie menu for editor tools (task 93). Right-click the Pixel
art canvas, or press Q, and a radial wheel opens at the
cursor with all seven editor tools around a center dial
showing the current tool. Flick toward a slice and release
to pick it; Esc or a click outside closes with no change.
Number keys 1 to 7 pick the tools straight off, for anyone
who can't flick precisely. The tool buttons work exactly as
before — the wheel is an addition, not a replacement.

## 0.85 — 2026-11-18

Hover-scrub the frame strip (task 92). Hovering a frame
thumbnail in the Video tab's strip previews that frame in
the Animation preview without loading it — the current
frame, the counter, and the scrubber all stay where they
were, and moving off puts the current frame back.
Thumbnails are built once when the strip loads, so the
scrub never waits on a rebuild. Double-click a thumbnail
to jump to that frame. Nothing else behaves differently.

## 0.84 — 2026-11-18

Hold to compare and hover to preview (task 91). The
Pixel art pane and the Animation preview each have a
"Hold to see the original" button: hold it and the
original shows in place of the result, let go and the
result comes back. The Video preview has never had an
original view before — it shows the extracted frame
before pixelize. Hovering a preset or a palette in its
picker previews its effect on the spot, without
applying anything — the previews are rendered ahead of
time, so hovering never waits on a render. Moving off
puts the current result back; clicking applies as
before. Nothing else behaves differently.

## 0.83 — 2026-11-18

Silent update check and ask-first auto-update (task 103).
Pixel Forge now checks for a newer release each time it
starts, quietly — up to date means nothing happens at all,
and the Help menu switch still turns the check off. When a
newer release is out, a popup asks first: Update downloads
it, checks its checksum against the checksum file published
with the release, and installs it over the current install
(the venv and your library and models are untouched), then
asks whether to restart now or on the next start. The
download shows progress in the status bar, can be cancelled,
and resumes where it stopped. An update never starts while
another long job is running. Nothing else behaves differently.

## 0.82 — 2026-11-17

Activity light, progress, and Cancel (task 90). The status bar
now shows what the app is doing while it works: a square accent
dot and a short line naming the operation, with a real count
where one can be measured ("Pixelizing frame 12 of 40",
"Generating 2 of 3 candidates"). Video extraction can be
cancelled mid-run now, and the old frames stay. The
indicator's Cancel button stops any operation that offers one.
Exports, library copies, and the update check show busy text
while they run. Nothing else behaves differently.

## 0.81 — 2026-11-17

The pixel-grid motif, fixed properly (task 88). The lists, the
tab columns, and the preview panes now sit on a subtle pixel
grid — one grid per theme, in both dark and light. The v0.79
attempt failed because the tile path was relative, so Qt could
not load it at all; the path is absolute now, and the grid is a
stylesheet rule, so it survives resizing, hiding, and switching
themes without ever being re-applied. Text stays readable: every
text color still clears the contrast bar, even where a grid line
passes behind it. The grid's checks skip when the tile pictures
are not there, so a plain copy of the code still passes.
Nothing behaves differently.

## 0.80 — 2026-11-16

Plain-words field explanations (task 89). Every field on
the Image and Video tabs now explains itself in one plain
line directly underneath it — fps, Nth frame, max colors,
dithering, sizes, and the rest, in words a child or
grandparent can read. The tooltips stay as a second layer.
Nothing behaves differently.

## 0.79 — 2026-11-16

Pixel-native visual identity (task 88). The app now looks
like pixel art instead of the same flat dark grey: square
corners on buttons, inputs, sliders, and tabs; chunky
square tabs with an accent bar on the one you are on;
square checkboxes that fill with the accent when ticked;
and the menu bar, menus, tooltips, and progress bars in
the same look. One accent color carries it in each theme,
and every text color still clears the contrast bar. No
blur, no translucency, nothing animated — the look costs
nothing on a slow machine. No layout moved and nothing
behaves differently.

## 0.78 — 2026-11-16

Progressive disclosure on the Video tab (task 87). The
control column was one long scroll of 61 widgets with the
Export buttons below the fold; it is now six collapsible
sections — Frames, Size, Palette, Preset, Animation,
Export — and more than one can stay open at once. Frames
starts open, the settings sections start closed, and each
section reopens the way you left it. Export sits pinned
below the scroll area, so the export buttons are always
visible without scrolling at the default window size.
Nothing was removed: every control is still there, in its
section, working as before.

## 0.77 — 2026-11-15

Full menu bar and a built-in How to Use index (task 86).
The menu bar is now a real Windows-style menu: File, Edit,
View, Tools, Help. File opens an image or a video directly
and quits the app; View fits the preview to its pane; the
new Tools menu runs the tools where they live (remove the
background, snap to the pixel grid, make a normal map, make
a sprite, pick up the text tool) and explains the command
line self-test. Help opens the How to Use index: one window
with a section per tab plus first steps, in plain words,
every entry naming where the thing lives. It stays open
while you work and reopens after close.

## 0.76 — 2026-11-15

Code restructure (task 58): no behavior change, no visible
change. The window code was one file of over 13,000 lines;
it is now split by tab, one module per tab plus a shared
module for the dialogs and workers and a core module for the
window itself. The old module still exists as a thin shim,
so everything that imported from it keeps working. The
per-tab handlers that were written out three times (size
preset, custom size, control changed, zoom) are now one
shared implementation each, with the tab handlers passing
their tab along. The export handlers stay per-tab: their
work genuinely differs. Fixed during verification: when
ffmpeg failed while writing a GIF, the error message itself
crashed (one placeholder for two values), hiding the real
error behind a TypeError. It now shows the last three lines
of ffmpeg's error, like the frame-extraction error does.

## 0.75 — 2026-11-15

Autosave (task 55): crash recovery for in-progress work. The
window writes what you have open to a recovery file as you
work. The writes are debounced and atomic, and skipped when
nothing changed. A marker notes that a run is in progress.
If Pixel Forge
closes unexpectedly, the next launch offers to bring the work
back: the image + settings (and edited pixels, which are saved
with the recovery), the video + keep/drop choices, the prompt
batch + typed prompt, the code import, the tileset bases, and
the tab you were on. A clean exit leaves no marker and no
recovery file, so a normal launch starts fresh as before. A
recovery file that cannot be read starts fresh with a plain
message instead of breaking startup. There is no toggle: crash
recovery is always on. Frames from the sheet splitter have no
video to re-extract from, so they are not recovered; a
recovered edited result keeps its pixels but not its layer
structure.

## 0.74 — 2026-11-15

Test coverage (task 59): no product behavior changes, only
tests. The review's B1-B5 and B9-B11 findings were audited
first, and every one already has a regression test from the
version that fixed it, so none needed adding. What was
genuinely missing is now covered: the installer's apt/pip
fallback chain has its own test file (the apt path, the pip
path, the order they are tried, the plain messages when both
fail); installer failure paths that had no test (a venv that
fails to create, a packages step with no venv to install into,
a pip install that exits 0 but leaves nothing importable, a
files step that cannot write its shortcuts or icons, a step
that raises instead of returning a result); and a timing
smoke test (a 4000 x 3000 photo pixelizes to 64 x 64 and to
its capped texture size inside generous bounds, so a
regression back to walking all 12 million pixels fails
loudly instead of freezing the window).

## 0.73 — 2026-11-15

Performance work (task 60): the same pixel art, faster.
median_cut no longer rebuilds three per-channel lists per
box per split — each box carries its cached channel ranges,
so a 512 x 512 noise image builds its palette in a fraction
of the time. quantize precomputes the 16 Bayer dither shifts
and caches nearest-color lookups by packed color, and the
nearest-color distance itself is now exact integer math
(512x the documented redmean distance, so the winner is
identical). count_opaque_colors walks the raw bytes once
instead of building a tuple list. And the Original pane no
longer redraws on every zoom drag — its pixmap is cached
until the source image or its fit changes (Image tab and
Prompt tab). Nothing visible changes except speed: palettes
and pixels are byte-identical to v0.72, pinned by tests.

## 0.72 — 2026-11-14

`sheet` on an existing file says what is wrong (task 81):
`pixel-forge sheet FILE` used to exit 1 with "not found:
<path>", which told the user the file did not exist when it
did. It now says "not a folder: <path>". A path that really
is missing still says "not found". The fix is in
load_frame_dir, the one place that loads a frame folder, so
every path that uses it reports the same plain reason.

## 0.71 — 2026-11-14

Rounded blob tileset variant (task 82): blob sets now come
in two shapes. Square is the current look and stays the
default: straight cuts, and an isolated painted cell shows
nothing. Rounded is the classic sub-blob look: a quadrant
with no adjacent neighbors is an outer curve, so an isolated
cell renders as a rounded diamond, and convex corners are
rounded curves instead of square notches. Same 47 masks
either way; quadrants that are whole or one-edge are
identical in both shapes. Pick the shape on the Tileset tab
(Blob shape, shown in blob mode) or with --blob-shape on
the command line. Nothing is picked by default: until a
shape is picked, the square construction is what the app
already does.

## 0.70 — 2026-11-14

Live generation verification harness (task 70): pixel-forge
--self-test (or pixel-forge self-test) proves the Prompt
tab's live path in one step. It checks the image engine and
the model are really there (a partial model is not a model),
runs one real 4-step generation from a fixed prompt and seed
through the same path the Prompt tab uses, pixelizes the
result the same way, and reports timing and output in plain
words. Runs live in ~/.local/share/pixel-forge/self-test/,
one timestamped folder per run. A failed run names the stage
that failed and why, and exits 1. --out works with the
--self-test flag too, the same as with the subcommand.

## 0.69 — 2026-11-14

Update mechanism (task 48): the Help menu has Check for
updates, which asks GitHub whether a newer Pixel Forge is out,
and Check for updates on startup, which turns the same check
on once per launch. Off by default: with the default settings
the app makes no network request at all. When a newer release
is out, the app says so plainly, with the version, and offers
the release page to open in the browser. The check never
downloads or installs anything: the user downloads the new
release themselves. The request is a plain GET to the public
releases endpoint; it sends no identifying information.

## 0.68 — 2026-11-14

Text / label tools on sprites (task 47): the pixel preview's
editor toolbar has a Text tool: click where the text goes and
a dialog opens with the text, the font, the size, the color,
and the position, with a preview of the stamp on the sprite.
Two fonts: the built-in pixel font (a 5 x 7 bitmap font, pixel
art by construction, at a scale of 1 to 4) and any font
installed on the machine (size 6 to 64 pixels, rendered
without antialiasing and thresholded to whole pixels, so a
system-font stamp is exactly as crisp as a pixel-font one).
The stamp paints opaque color onto the active layer and is one
undo step like every other edit. Same step on the command line
in the pixel font only: pixel-forge stamp-text sprite.png
"SHOP" --x 4 --y 2 --color "#ffcc00".

## 0.67 — 2026-11-14

Skin reassembly + 3D preview (task 45): the Code tab's skin
view has an Export skin PNG button that rebuilds the loaded
skin as one canonical 64x64 PNG — a classic 64x32 skin comes
out with its left limbs mirrored in and its overlays left
transparent, and a 64x64 skin comes back unchanged — and a 3D
preview button that opens the skin on a blocky figure in its
own window. Drag the figure to turn it around and see every
side; the overlay layers (hat, jacket, sleeves, pants) show
when the skin has them. Same step on the command line:
pixel-forge skin steve.png --reassemble.

## 0.66 — 2026-11-14

Seeded procedural generators (task 44): the Image tab has a
Generate section that makes a sprite from a number. Pick a kind,
Mirrored mask, Tree, or Item, type a seed, press Generate, and
the sprite loads into the tab like any imported image, ready to
edit, export, or save to the library. The same seed and kind
always make the same sprite, so a seed is worth writing down:
the section shows the seed that made the current sprite, and
Random picks a fresh one. Same step on the command line:
pixel-forge generate --kind tree --seed 1234.

## 0.65 — 2026-11-14

Normal-map generation for 2D lighting (task 43): the Image tab
has a Normal map section that makes a normal map from the
pixelized sprite: bright reads as high, dark as low, and a Sobel
filter reads the slope at every pixel, so a 2D game engine can
light the sprite as if it had depth. Strength sets how strong
the relief is (0.25 to 4.00, default 1.00, the true slope).
Generation runs in the background with Cancel, the map shows in
place of the sprite until the toggle switches back, and Export
normal map saves it as a PNG. The map uses the green-up
convention 2D lighting expects, keeps the sprite's transparency,
and belongs to the result it was made from: a control change,
an edit, or a new load clears it. Same step on the command line
as `pixel-forge normal-map INPUT [--strength N] [--out OUT.png]`.

## 0.64 — 2026-11-14

Code input expansion (task 46) — the Code tab now reads JSON
sprite files (Aseprite JSON export with its sheet image, plain
pixel/palette JSON, named sprites) and C#, GDScript, and Lua
(Unity/Godot/Love2D code was invisible before): colors, palettes,
pixel maps, image references, and rects. Image files referenced
by code are followed and shown as assets when they sit next to
the code file (a missing file is a plain note, an absolute path
is never followed silently). A single color renders as a swatch,
a rect is reported as a frame region. Also in this release: a
deeply-nested hostile file is refused plainly instead of reaching
the GUI uncaught; detected items now appear in true file order
(Python's walk was breadth-first); the JS scan is linear instead
of quadratic (a 40,000-assignment file parses in well under a
second, down from over 6 seconds); 0xAARRGGBB int colors parse
with the alpha first; seven more named colors (skyblue, crimson,
violet, turquoise, coral, khaki, indigo); and code files over
5 MB are refused before parsing, with the size named.

## 0.63 — 2026-11-14

Pixel-grid snap for AI output (task 42) — the Image tab has a
Snap to pixel grid button that cleans up an AI image meant to
be pixel art: it finds the image's native pixel grid, takes
the middle color of each cell, and quantises to the current
palette, and the result replaces the loaded image. Detection
is honest — a smooth photo or a grid too faint to read says
so plainly and the image is left alone, and an already-clean
sprite says so too. It runs in a worker with Cancel, so the
window stays responsive (detection takes a few seconds on a
large image). The CLI has the same step as `pixel-forge
convert --snap-to-grid`: a gridless file is an error on its
own, or skipped in a folder convert. The approach is the
sprite-forge toolkit's clean pipeline (detect, median per
cell, quantise), reimplemented in Pixel Forge's own code.
Proven on a known sprite upscaled with smoothed edges (the
realistic AI case): the snap recovers the original almost
exactly.

## 0.62 — 2026-11-14

Local background removal (task 41) — the Image tab has a
Remove background button that runs the loaded image through
rembg's u2net model on this machine: the subject stays, the
rest goes transparent, and the result replaces the loaded
image. It runs in a background process with Cancel, so the
window never freezes and the model's memory is freed when it
finishes. The model is the small one (u2net.onnx, about
176 MB), pinned by exact size and SHA-256; the packages
(rembg + onnxruntime) and the model are optional — the
installer offers them as a ticked-off checkbox (or
install.sh --with-bgremove), and without them the button
says plainly what to install. The button checks the packages
under the interpreter the removal runs under, so a
PIXELFORGE_BGREMOVE_PYTHON override pointing at another
python with rembg installed works too. Proven on a real
photo in the sandbox (a corgi: background gone, the whole
dog kept) with a peak of about 800 MB of memory.

## 0.61 — 2026-11-14

A 0-size library image reads as broken instead of crashing
(task 77) — the library preview divided by the image size, so
a 0x0 image would have crashed with a division by zero. That
cannot happen from a file on disk (the loader rejects 0-size
images), but one that ever gets through now shows the plain
"Can't read this image" marker in the grid and the preview,
with the reason, instead of dividing.

## 0.60 — 2026-11-14

One error type for a bad max_colors (task 78) —
select_palette_colors used to raise ValueError for
max_colors under 1 while median_cut raised PixelForgeError
for the same condition, so a caller catching one type
missed the other. Both now raise PixelForgeError, with the
message unchanged. The other palettes.py and pixelize.py
validators were checked and already raise PixelForgeError.

## 0.59 — 2026-11-14

A light/dark theme toggle (task 67) — the dark theme was
hardcoded with no way to change it. The View menu now has a
Light theme switch that applies at once and is remembered for
the next launch; first launch with nothing saved still opens
dark. The light theme meets the same contrast bar as the
task-22 polish pass (WCAG AA 4.5:1, measured in the tests).

## 0.58 — 2026-11-14

The window remembers its size and position (task 66) — it
used to open 1020x640 every time and remember nothing. The
geometry is saved when the window closes and restored on the
next launch, clamped to the current screen so a saved position
from a bigger or second monitor never strands the window
off-screen. First launch with nothing saved still opens
1020x640.

## 0.57 — 2026-11-14

Broken library images get a marker (task 68) — a library
entry whose file is present but unreadable used to show as a
plain dark-gray square with nothing saying it was broken, and
the preview claimed "File missing" for a file that was right
there. The grid now marks such an entry "(broken)" with the
reason in its tooltip, and the preview says "Can't read this
image" with the reason where known (a damaged file reads as
damaged, a missing file still reads as missing). The entry
stays in the list, Repair missing still works, and a readable
entry is untouched.

## 0.56 — 2026-11-14

Library "texture" source (task 79) — a game asset saved from
the Code tab used to be recorded as source "skin" even when it
was a plain texture (or a 64x64 non-skin treated as a texture
via the override). The library now has a "texture" source: the
save path records the source from how the asset is actually
being treated, and the Library tab's From filter offers
Texture alongside Skin. A real skin still saves as "skin", and
old entries load unchanged.

## 0.55 — 2026-11-14

Native GIF frame delays preserved on import (task 83) — a GIF
imported through the Video tab used to be resampled to the
extraction fps and every frame got the Sheet fps default, so
the GIF's own timing was lost. A GIF now extracts at its own
rate, frame for frame, and each frame keeps the delay from the
file (read with ffprobe, one duration per frame). A GIF or a
frame whose delay cannot be read still gets the Sheet fps
default — the import never fails over timing. Video imports
are unchanged. Also: the fps-controls test waits 60 seconds
for its video like its siblings (task 100, test-only).

## 0.54 — 2026-11-14

Keeper/batch mismatch fixed (task 80) — picking a candidate
used to mark it the keeper in batch.json before loading its
image, so a corrupt candidate left batch.json naming the bad
file as keeper while the tab kept the good one. The pick now
loads the image first and only marks the keeper once the load
succeeds, so the batch record and the tab can never disagree:
a failed pick leaves batch.json untouched.

## 0.53 — 2026-11-13

Installer hardening, round 2 (task 76) — the GUI installer and
install.sh, kept in step. Disk space is checked before the big
writes: the venv step refuses when the disk cannot hold the
install, and the image-engine step refuses before the 30-minute
build and the 2.1 GB model download, naming how much is free
against how much is needed; a disk whose free space cannot be
read never refuses. The cheap steps now run first (venv,
packages) and the image engine runs last among the heavy work,
so a failure shows up in minutes, not after a half-hour build.
The progress bar moves within a step: cmake's own percent
output drives it during the build, and the model download's
bytes-so-far drives it during the download — no faked
percentages, no timer. Cancel stops the current step (the
running command is killed at once) and the install reports
cancelled, never success; the engine build and the model
download still resume on the next run, and Ctrl-C in install.sh
stops cleanly the same way. A failed apt or pip step now shows
the last 20 lines of its output at the failure, so it can be
diagnosed. The installer window shows the version it installs
(0.53, from the package), and install.sh prints it at the
start. And there is an Uninstall entry in the app menu: both
installers copy uninstall.sh into the install folder and write
a menu entry that runs it in a terminal (a menu entry, not a
button in the installer window, so install.sh users get the
same entry point). The v0.51 resume behavior is unchanged —
persistent build folder, checkout reuse, partial-model
detection — and the engine build, the job cap, and the model
download command are untouched.

## 0.52 — 2026-11-13

Library export of a sheet no longer produces a stale pair (task
75): exporting a sheet under a new name rewrote nothing, so the
exported JSON's "sheet" field still named the library PNG while
the exported PNG had the name the user picked. The export now
rewrites "sheet" to the exported PNG's name, using the same
rewrite the library itself uses when a sheet is added (task 62)
— atomic write, the library's own meta file never touched, a
meta that is not a JSON object copied verbatim as before. A
meta JSON with no "sheet" key gets the key added, naming the
exported PNG. Exporting the whole library (Export library)
keeps the file names, so its pairs were already
self-consistent — now pinned by a test instead of assumed.

## 0.51 — 2026-11-13

Installer hardening — tasks 84 + 85 (from Joshua's real-PC
install, where the image-engine build froze his desktop at 92%
of the compile):

- The engine source build caps its parallel jobs on low-memory
  machines (task 84): under 16 GB of available memory it builds
  with 2 jobs instead of one per core, so the desktop stays
  usable while the compile runs. At 16 GB or more, or when the
  memory cannot be read, it uses every core as before. The
  installer logs the job count it chose. Both installers (the
  GUI installer and install.sh) use the same rule.
- The image-engine step is resumable (task 85): the checkout
  and the build now live in a persistent folder under
  ~/.local/share/pixel-forge/sd-build instead of a temp dir, so
  a freeze or failure mid-build resumes on the next run — the
  checkout is reused when it is already at the pinned release
  (or updated to it), and cmake --build reuses the objects
  already compiled. A build folder with no finished setup is
  cleared and configured fresh, and a resumed build that fails
  is rebuilt once from clean before the step gives up. After a
  successful install the build files are removed (the installed
  engine stays in /opt/sd.cpp) — the log says what was kept and
  what was removed.
- A partial model download no longer passes as the finished
  model: a file named LCM_Dreamshaper_v7-f16.gguf at the wrong
  size is treated as an interrupted download, and the next run
  resumes it (curl -C -) instead of calling the install done.
  A full-size model is still kept without a download, and a
  renamed .gguf keeps the old behavior.

## 0.50 — 2026-11-13

Spritesheet / GIF import + splitter — task-list item #40:

- New "Split spritesheet" button on the Video tab, opening a
  splitter dialog: pick a sheet PNG and it comes back as frames
  in the strip, ready for the sheet, animation, and export flow.
  When a metadata JSON sits next to the sheet (same stem), it is
  filled in automatically and the split honors it — the frames
  come back pixel-identical with their per-frame durations and
  animation tags. Clearing the metadata switches to the grid
  form, for bare-grid sheets (Kenney / itch.io / OpenGameArt
  style, no metadata): give the frame size or the number of
  columns and rows, plus spacing and margin when the sheet has
  them, and a live frame-count estimate shows before you split.
  Nothing is picked or pre-filled by default — the dialog opens
  with no sheet, no metadata, and every grid number unset, and
  Split stays disabled until the numbers describe a whole grid.
  A grid that does not divide the sheet evenly names the problem
  instead of splitting a partial grid, and a PNG whose size does
  not match its metadata refuses as "not a pair" instead of
  cutting wrong frames. Errors show in the dialog's info line —
  no message boxes.
- New stdlib functions in pixel_forge/spritesheet.py: grid_layout
  (grid geometry from a frame size or from column/row counts,
  both forms must agree when both are given), frames_from_grid,
  find_sibling_metadata, and split_with_metadata (frames,
  durations, and tags from a loaded metadata dict; a frame with
  no duration or a 0 duration falls back to the metadata fps).
- New `pixel-forge split-sheet` command mirroring the dialog:
  sheet PNG + optional --meta (default: the sibling JSON),
  or --grid WxH / --cols + --rows with --spacing and --margin;
  --json reports the mode, frame count, durations, and tags.
  Metadata and grid flags cannot be combined, and spacing and
  margin only apply to a grid split — both refuse plainly, never
  silently ignored. All failures are plain one-line errors, no
  tracebacks.
- Split frames land as finished pixel art: there is no raw set
  to re-pixelize and no video to re-extract, so the size and
  palette controls leave them alone, and a video run in flight
  is orphaned so its late result cannot overwrite the split.
- GIF import (v0.36) verified end to end: a GIF imported through
  the Video tab lands its frames in the strip, playable and
  exportable. Its per-frame delays are not preserved — durations
  follow the Sheet fps default, the same as every video import;
  preserving native GIF delays needs native-rate extraction and
  is a separate task, not a defect in this one.
- Fixed in place: undoing a keep/drop step recorded against
  frames that a later import or split replaced used to index
  out of range in _apply_keep. A keep list that does not match
  the current frame count is now ignored instead of applied.

## 0.49 — 2026-11-13

Palette import + custom palettes — task-list item #39:

- New stdlib-only module pixel_forge/palette_io.py: importers
  for Lospec `.hex` (one hex color per line, with or without
  `#`, CRLF or LF), GIMP `.gpl` (header lines, then
  `R G B [name]`), JASC-PAL `.pal` (count must match the data
  lines), Adobe `.ase` (binary, parsed with struct — RGB
  entries only, CMYK/LAB/GRAY entries ignored, and a palette
  of only non-RGB entries refuses saying no RGB colors were
  found), and Lospec `.txt` (one RRGGBB per line, optionally
  followed by a name). Every parser refuses plainly naming
  the file and what was wrong, instead of silently dropping
  colors; 0 colors refuses, more than 256 refuses naming the
  count, and duplicate colors are kept as-is (the file is
  the authority — dedupe is the editor's job). Exporters for
  `.hex` and `.gpl`.
- Three popular palettes bundled as built-ins, copied exactly
  from Lospec's own files: Resurrect 64 (64 colors), Endesga
  32 (32), Sweetie 16 (16). Counts and first colors are
  pinned by tests against the .hex files.
- User palettes, saved like presets: a PaletteStore keeps
  them in `palettes.json` inside the library folder, atomic
  writes (tmp + fsync + os.replace), one bad entry skipped
  with a warning naming it (the v0.21 rule — never drop all
  user palettes for one bad one), a wholly unparseable file
  still raises. A user palette is {name, colors:
  ["#rrggbb", ...]}; names must not collide with a built-in
  key or label, and saving over an existing user name
  replaces it. The four palette pickers (Image, Video,
  Prompt, Code) list built-ins then user palettes, separated;
  a picker whose saved palette is gone falls back to "From
  image" with a plain note, never a crash — and a preset
  naming a missing palette does the same.
- Palette editor dialog (the audit's addition): "Palettes..."
  on the Image tab, next to the palette combo. It lists all
  palettes with a swatch strip each, opens with no palette
  picked, and lets the user create a palette (from empty or
  from an existing palette), edit a user palette (add a color
  via the color picker, remove, move up/down, edit a hex by
  typing it), rename, delete (Yes/No, default No), import a
  palette file in any of the five formats, export a palette
  to .hex/.gpl, and duplicate. Built-ins are read-only —
  duplicate one to edit it. The four pickers refresh after
  any change.
- "Extract palette..." on the Image tab: runs the existing
  median-cut at 16 colors on the current image and opens the
  editor's create flow pre-filled with those colors and a
  suggested name (the image's stem + " palette"). Disabled
  with no image loaded.
- Perceptually weighted nearest-color: nearest_color now uses
  the redmean approximation instead of squared Euclidean
  distance — rmean = (r1+r2)/2, red weighted by
  (2 + rmean/256), green by 4, blue by (2 + (255-rmean)/256).
  Ties still go to the earliest palette entry and the cache
  still works. This moves pixelize output wherever two
  palette entries were near-tied: 48 reference hashes moved,
  and every one was verified by hand — each changed pixel is
  redmean-closer to its (dither-shifted) source color than
  the color v0.48 picked, and the two cases where the
  median-cut subset itself changed are 5.5% and 2.5% better
  in total redmean error. The clearest sample: pure green on
  grayscale used to map to mid-gray (85,85,85) and now maps
  to light gray (119,119,119), which is the closer match in
  brightness — the point of the perceptual metric.
- CLI: `pixel-forge palettes list` (built-ins + user, with
  counts), `import FILE [--name NAME]` (default: the file's
  stem; a clash refuses), `export NAME --out FILE` (.hex or
  .gpl by extension), `delete NAME` (refuses a built-in),
  `extract IMAGE [--colors N] [--name NAME]` (median-cut N
  colors, default 16; a clash refuses rather than silently
  clobbering a hand-edited palette). All with --json/--quiet
  like the other commands. `--palette` on convert/frames/
  prompt/presets save now accepts any palette key, built-in
  or saved, by name.
- A .gitignore at the tree root (from Joshua's secrets rule):
  .env, providers.json, local config, private key files, and
  Python/build noise. No secrets were in the code — the audit
  of the tree and the full repo history found none — but
  there was no .gitignore to keep them out.

## 0.48 — 2026-11-13

Proper atlas packing — task-list item #38:

- New stdlib-only module pixel_forge/atlas.py: MaxRects
  bin-packing (Best Short Side Fit) for mixed-size sprites,
  alongside the grid packer — the grid path is untouched and
  the `sheet` CLI without --pack is byte-identical to v0.47
  (pinned by a test against the PNG hash + JSON recorded from
  the v0.47 CLI). Sprites are never rotated — rotating pixel
  art changes its look, so a sprite that fits only sideways
  does not fit. Sprites place largest first; the frames list
  keeps input order, so animation frames stay in playback
  order. The sheet grows to fit up to --max-size (default
  1024) and is cropped to the union of its cells.
- Trim cuts each sprite to the bounding box of its
  non-transparent pixels and records the insets, so a game can
  put the sprite back where it was. A fully transparent sprite
  trims to a 1 x 1 transparent tile and KEEPS its placement —
  the frame count never changes silently.
- Padding is a ring kept around every sprite (default 1, the
  atlas convention): the gap between two sprites is twice the
  padding and the sheet edge carries one padding ring. Extrude
  repeats each sprite's edge pixels outward into its own ring
  (default 0, never more than the padding — extrude past the
  padding refuses plainly), the standard fix for bleeding when
  the atlas is scaled; it can never reach another sprite.
- Multipack spills to more sheets (stem_0.png, stem_1.png,
  ...) when the sprites do not fit in one sheet at the cap;
  every sprite is placed exactly once, on exactly one sheet.
  Without --multipack the packer refuses plainly naming the
  count that did not fit and the cap. A sprite bigger than the
  cap refuses naming the sprite and the cap.
- Dedupe packs byte-identical sprites once (on the trimmed
  pixels when trim is on); the other names become aliases of
  the same rect, and the result reports the count. An aliased
  frame's duration is the first occurrence's duration — the
  atlas stores one rect per unique sprite, so duplicate frames
  share the first one's timing.
- Pivots (default center 0.5, 0.5) and optional 9-slice
  borders ride in the metadata, per sprite. The packer records
  9-slice borders; it does not render 9-slice.
- New metadata format `pixel-forge-atlas` version 1 (the
  `pixel-forge-spritesheet` format is not reused or broken):
  packer name, settings, the sheets list (one PNG per sheet),
  and the frames list with sheet index, rect, source size,
  trim insets, pivot, 9-slice borders, aliases, and duration.
  The JSON write is atomic. Durations and animation tags ride
  along from the Video tab, like the grid format.
- CLI: `pixel-forge sheet DIR` gains --pack {grid,maxrects}
  (default grid), --trim, --padding (default 0 for grid, 1
  for maxrects), --extrude, --max-size, --multipack, --pivot,
  --slice. Under maxrects the meta JSON is the atlas format;
  --json reports the written files, the sheet count, and the
  dedupe count. A maxrects flag with the grid packer (or
  --cols with maxrects, or --pack maxrects with an engine
  format) refuses plainly instead of silently ignoring what
  was asked for.
- GUI: the Video tab's Spritesheet section gains a Packing
  combo (Grid / MaxRects, starting on Grid — that IS the
  current behavior, not a pre-selection), a Trim checkbox (off
  by default), an Atlas padding spin (0-64, default 1), and an
  Extrude spin (0-16, default 0). The grid controls stay
  disabled under MaxRects and the atlas controls under Grid.
  Export spritesheet routes through the atlas packer when
  MaxRects is picked (multipack on, so a big set writes
  stem_0/stem_1 PNGs with one JSON naming them all) and the
  status bar names what was written ("Exported atlas: 2
  sheets, 16 frames, 3 deduped"). The preview dialog shows the
  packed sheet either way and plays the animation from it —
  under maxrects a deduped frame still plays in its own slot
  at its own duration.
- Deliberately not done: no rotation; no atlas loader (the
  atlas is an export format — the library still stores grid
  sheets); the packing controls are not preset fields and
  have no undo (export settings, like the engine export);
  the engine exporters still pack a grid.

## 0.47 — 2026-11-13

Tileset / autotile tools — task-list item #37:

- New stdlib-only module pixel_forge/tileset.py: Wang 16 and blob
  47 tilesets from base tiles, Tiled .tsx + demo .tmx export, and
  Godot 4 .tres export. The tileset PNG packs through the native
  writer's pack_frames — no second packer.
- Wang 16: from two same-size base tiles (terrain A + terrain B;
  mismatched sizes refuse plainly). The 16 tiles cover every
  combination of the 4 edges — tile index = the 4-bit edge mask,
  bit 0 = north, 1 = east, 2 = south, 3 = west, a set bit =
  terrain B; tile 0 is all A, tile 15 is all B. Each tile is
  built quadrant by quadrant from the two base tiles: a quadrant
  whose two edges agree takes that terrain's quadrant, a quadrant
  whose edges differ gets a diagonal split along the corner
  diagonal. Diagonal pixels take the quadrant's horizontal edge
  terrain, and the corner pixel belongs to both edges — the
  edge-pixel tests skip corner pixels.
- Blob 47: from one base tile (the terrain, drawn against
  transparency). The 47 tiles cover every combination of 4 edge
  neighbors + 4 corner neighbors, minus the impossible cases (a
  corner neighbor with neither adjacent edge neighbor can never
  show). Neighbor bits run clockwise from north: bit 0 = N,
  1 = NE, 2 = E, 3 = SE, 4 = S, 5 = SW, 6 = W, 7 = NW. The 47
  valid masks, sorted ascending, are the tile indices (mask 0 =
  index 0, mask 255 = index 46). Each quadrant shows the base
  tile's quadrant when its corner's neighbors are present, is
  cut with a diagonal when the corner neighbor is missing but
  both edges are present, shows the half next to the edge when
  exactly one edge is present, and is transparent when no
  adjacent neighbor is present — so the no-neighbors tile
  (mask 0) is fully transparent and an isolated painted cell
  shows nothing; paint at least two adjacent cells to see
  terrain. The all-neighbors tile (mask 255) is the base tile
  unchanged. This follows the task's construction, which differs
  from the classic sub-blob one (where a no-edge quadrant is an
  outer curve and an isolated cell renders as a diamond); if the
  rounded variant is wanted later it is a small follow-up.
- autotile_map(grid): a pure function — given a 2D grid of
  booleans, returns the blob tile index for each cell, computed
  from its 8 neighbors (out-of-bounds counts as absent). A
  corner neighbor only counts when both adjacent edges are set,
  so a diagonal-only neighbor never produces a mask with no
  tile. Empty cells return None. wang_map(grid) is the symmetric
  function for Wang sets: the index comes from the 4 edge
  neighbors' terrains (bit 0 = north neighbor is B), and the
  cell's own terrain does not enter the index.
- Tiled .tsx export: a TSX tileset file (xml.etree, not string
  concatenation) referencing the tileset PNG — tilewidth,
  tileheight, tilecount, columns, and a <wangsets> block with one
  wangset: two wangcolors (Terrain A / Terrain B) for Wang, one
  (Terrain) for blob, plus one <wangtile> per tile carrying its
  Wang ID in Tiled's clockwise order (top edge, top-right
  corner, right edge, bottom-right corner, bottom edge,
  bottom-left corner, left edge, top-left corner). The blob
  mask bits are that same clockwise order, so a blob tile's
  Wang ID is its mask. A Wang tile's corner takes the next
  edge clockwise, since a diagonal-split corner is half A
  half B and Tiled wants one color per corner.
- Tiled .tmx export: a minimal valid TMX demo map (default
  10x10, one tile layer, CSV layer data) referencing the .tsx.
  In blob mode a terrain rectangle sits in the middle of an
  empty map, each cell's tile picked by autotile_map. In Wang
  mode the whole map is filled — terrain A background with a
  terrain B rectangle — each cell's tile picked by wang_map.
  The demo map is named <stem>-demo.tmx so it is clear it is
  a demo.
- Godot 4 .tres export: a TileSet resource in Godot 4's text
  format — [gd_resource type="TileSet" format=3], an
  ext_resource for the PNG (res://<png-name>, same folder as
  the .tres in the Godot project), a TileSetAtlasSource with
  tile_size and one tile per atlas cell (X:Y/0 = 0), and a
  TileSetTerrainSet in match-corners-and-sides mode with the
  terrains plus per-tile terrain bits matching each tile's
  mask (terrains_peering_bit/<name> per tile, set after the
  tile declaration). A blob tile's center terrain is the
  terrain, except the mask-0 tile (-1, no terrain); a Wang
  tile's center terrain is the majority terrain of its pixels
  (a tie goes to terrain A). No uids — Godot assigns one on
  import.
- GUI: a 6th tab, "Tileset" (last, after Library). A mode
  combo (Wang 16 / Blob 47) with nothing selected by default —
  Generate stays disabled until a mode is picked and the needed
  base tile(s) are chosen. One base-tile picker in blob mode,
  two in Wang mode (the second picker hides as a unit in blob
  mode, and the first picker renames itself "Choose terrain A"
  in Wang mode). Each picker shows a small preview of its tile
  plus the file name and size. Generate builds the set and
  shows it in a grid preview with a count line ("16 tiles,
  32 x 32 each" / "47 tiles..."), a zoom slider with Fit, and
  export buttons: Export PNG, Export for Tiled (PNG + .tsx +
  demo .tmx), Export for Godot (PNG + .tres), and Save to
  library for the tileset PNG (saved as a plain file sprite —
  no "tileset" source exists yet; task 79 owns adding sources).
  A mode change or a new base tile clears the generated set —
  it was built from the old ones. Tab shortcuts extend to
  Ctrl+6, and Ctrl+O on the Tileset tab picks base tile A
  while Ctrl+S exports the PNG (a silent no-op with no set
  generated). A single image dropped on the window with the
  Tileset tab current loads as base tile A; a multi-image drop
  keeps the normal path.
- CLI: pixel-forge tileset --wang A.png B.png --out DIR /
  pixel-forge tileset --blob TILE.png --out DIR, plus
  --export {png,tsx,tmx,tres,all} (default all) and --map-size N
  (default 10, the demo .tmx size). --wang + --blob together is
  an argparse error (exit 2). --json reports mode, files, tiles,
  and export.
- Verified structurally here, not opened in the engines: the
  .tsx/.tmx parse back through xml.etree in the tests, the
  .tres passes text checks plus a bracket-balance check, and
  the demo maps decode to the expected GIDs — but there is no
  Tiled or Godot in the sandbox, so opening the exports in the
  real editors is a real-PC check. The README says so plainly.
- Not done: no rounded (classic sub-blob) variant — see the
  blob note above; no undo for tileset generation; no session
  restore of tileset base tiles (the session kinds are
  image/video/code/skin, and recording a base tile as "image"
  would restore it into the wrong tab).

## 0.46 — 2026-11-13

Engine-ready export — task-list item #36:

- New stdlib-only module pixel_forge/engine_export.py: one writer
  per game-engine preset, all taking the same inputs (frames,
  names, durations, tags, fps, columns, padding) and returning
  the files they wrote. The grid packing is the native writer's
  pack_frames — no second packer. The JSON writers are shaped
  after the formats' own exports.
- Aseprite JSON: sheet PNG + JSON in Aseprite's hash format —
  frames keyed by filename, each with its rect and its own
  duration in ms; meta with the PNG name, sheet size, scale
  "1", and frameTags when animation tags exist. Durations and
  tags are both carried.
- TexturePacker JSON: sheet PNG + JSON in TexturePacker's
  format — the same frame entries without durations, meta with
  scale 1 (a number, as TexturePacker writes it) and a
  smartupdate content hash of the PNG. The format has no place
  for frame durations or animation tags, so they are dropped —
  stated in the dialog, in the README, and here, never hidden.
- Phaser JSON and Pixi JSON: TexturePacker JSON, which
  Phaser's atlas loader and Pixi's Spritesheet both read, with
  the meta app naming the engine. Same drops as TexturePacker.
- Godot: sheet PNG + a JSON atlas in Aseprite's shape (frames,
  durations, frameTags). Set the texture Filter to Nearest on
  import. Godot has no built-in JSON-atlas import — the atlas
  is for script-driven use, and the .aseprite file from the
  Unity preset is what Godot's Aseprite Wizard reads.
- Unity: a minimal .aseprite file plus the sheet PNG. The
  writer follows the public .aseprite spec: a 128-byte header
  (magic 0xA5E0, 32-bit RGBA), one frame per animation frame
  with its duration in ms, a layer chunk, a zlib-compressed
  cel chunk per frame, a palette chunk with the distinct
  colors, and a tags chunk carrying the animation tags.
  Unity's 2D Aseprite Importer reads the .aseprite file.
  Frames, sizes, and durations live in WORD fields, so
  anything over 65535 fails with a plain error instead of
  wrapping silently.
- GameMaker: a horizontal strip named _stripN — all frames in
  one row, the frame count in the name. No JSON, no durations,
  no tags; a strip is just frames.
- GUI: an "Export for engine" button in the Video tab's
  Spritesheet section, enabled when kept frames exist. It
  opens a dialog with a preset combo (nothing picked by
  default — Export stays disabled until one is chosen), a note
  naming what the chosen preset writes and what it drops, and
  a folder picker. The export carries the kept frames, their
  durations, and the tags; the status bar names what was
  written.
- CLI: pixel-forge sheet DIR --format {native, aseprite,
  texturepacker, godot, unity, gamemaker, phaser, pixi}
  (default native — the existing behavior, byte-identical when
  --format is omitted). Engine formats write their files next
  to --out, named from its stem. A folder of PNGs carries no
  durations or tags, so every frame gets the uniform fps
  duration. --meta overrides the JSON path for the JSON
  presets and is refused plainly for Unity and GameMaker,
  which write no JSON. --json reports the written files.
- Verification note: the exports are verified structurally
  against the public specs — the .aseprite file is parsed
  back by a minimal reader in the test suite (magic, frame
  count, durations, chunk types, tags, palette, and cel pixels
  round-tripping to the source frames). No Aseprite binary,
  Godot, or Unity runs in the build sandbox, so opening the
  exports in the real engines is a real-PC check, not
  something proven here.

## 0.45 — 2026-11-13

Layers — task-list item #35:

- Layer stack: the Image tab's result is now a stack of layers,
  each one an image the same size as the result plus a name and
  a visible flag. A fresh pixelize produces one base layer
  named "Background". The Layers panel lists the stack top
  first, with Add layer (transparent, same size, named
  "Layer 2", "Layer 3", …), Delete layer, Move up, and Move
  down, plus a checkbox on each row for visibility.
  Double-click a layer's name to rename it. The Delete button
  disables when one layer remains, so the list never goes
  empty. The base layer is the ACTIVE layer on load — it is
  the only layer, so this is the working layer, not a
  selection in the nothing-selected-by-default sense.
- Compositing: standard Porter-Duff "over", bottom to top,
  honoring visibility — a hidden layer contributes nothing.
  The pure compositing lives in a stdlib-only module
  (pixel_forge/layers.py), bare-python testable. The preview
  shows the composited result; Export PNG and Save to library
  write the composited result. There is no layered file
  format in this version: the library stores flat PNGs, and
  export is flat.
- The editor draws on the ACTIVE layer: click a layer to make
  it active. Pencil, eraser, fill, line, and rectangle all
  paint the active layer, and the preview re-composites after
  every stroke. Fill fills the active layer's connected
  region. The eyedropper picks from the composited result —
  what you see is what you pick — and paints on the active
  layer. The color strip shows the distinct colors of the
  composited result.
- Undo: a pixel edit snapshots the active layer's before and
  after, and records which layer it edited, so a later edit
  on another layer never rewrites history. Add, delete, and
  reorder are each one undo step on the same stack ("Undo Add
  layer", "Undo Delete layer", "Undo Move layer"). Visibility
  toggles and renames are NOT undoable — view settings, like
  zoom. Deleting a layer asks first only when the layer has
  any non-transparent pixel (Yes/No, default No); deleting an
  empty layer asks nothing. Deleting the active layer makes
  the layer below it active, or the one above if it was the
  bottom layer.
- The re-pixelize guard generalizes: re-pixelizing (control
  change, preset, new load) replaces the whole stack with one
  fresh base layer, and asks first (same dialogs, default No)
  whenever the stack carries any edit — drawn pixels on any
  layer, an added layer, a reordered stack, or a deleted
  layer. Declining keeps the whole stack untouched. Undoing
  every edit clears the flag again, like v0.43. Fixed in
  place: loading a single frame from a library sheet set the
  source directly and bypassed the guard — it asks now, after
  the frame loads, so a failed load never asks about a load
  that is not happening.

## 0.44 — 2026-11-13

Animation timeline — task-list item #34:

- Per-frame durations: every kept frame has its own duration in
  milliseconds, shown and changed with a "Frame duration" spin
  box for the current frame (10–5000 ms). A new import starts
  every frame at 1000 / Sheet fps (125 ms at 8 fps); changing
  the Preview fps resets every frame to the new speed, since
  the fps is the base speed and the spin fine-tunes single
  frames on top of it. A hold frame is just a long duration —
  set one frame to 1000 ms and it stays on screen a full
  second. Durations follow their frames through strip reorder
  and keep/drop, and land in the sheet JSON's duration_ms per
  frame and in GIF export. Playback honors them: the timer
  re-arms from each frame's own duration as it lands.
  Changing the Sheet fps resets durations the same way the
  Preview fps does — otherwise the metadata would say one fps
  while every duration said another.
- Scrubber: a slider under the video preview jumps to any kept
  frame; dragging it pauses playback (it resumes only when
  Play is pressed again), and it tracks the current frame
  while playing.
- Onion skinning: an "Onion skin" checkbox ghosts the previous
  kept frame behind the current one at about 40% strength, so
  the motion between frames is visible — mixed into the colors
  where the current frame is opaque (video frames are opaque,
  so a plain overlay would show nothing) and a 40%-alpha ghost
  where it is transparent. Preview only: sheets, GIFs, and
  frame exports all use the plain frames. The first frame has
  no previous frame, so the toggle changes nothing there.
- Animation tags: a name plus a frame range over the kept
  frames (walk/idle/attack sets in one sheet). Add a tag with
  a name and from/to frames (positions in the kept order,
  1-based in the dialog); Play tag plays just that range,
  looping within it when Loop is on; Delete removes it.
  Nothing is pre-selected. Tag names must be unique — a
  duplicate is refused with a plain message. Tags are
  positions, not frame names: a reorder moves frames under a
  tag, a keep/drop shortens a tag that runs past the end and
  drops one with no frames left (the status bar says so), and
  a new extraction clears all tags. Tags are stored in the
  sheet metadata JSON as a top-level "tags" list, and old
  metadata without tags still loads. GIF export writes the
  selected tag's range when one is picked, all kept frames
  otherwise.
- GIF export: an "Export GIF" button next to the sheet export
  writes the kept frames (or the selected tag's range) as an
  animated GIF with the per-frame durations honored, looping
  forever. Built on ffmpeg's concat demuxer; a missing ffmpeg
  refuses loudly with the install fix, and an ffmpeg failure
  shows its error tail. The last frame is written twice so
  its duration is honored (the concat demuxer drops it
  otherwise), and the encoder's picture offsetting is off, so
  a single-pixel highlight survives (the default crop ate
  thin frames entirely).
- The spritesheet preview dialog plays the metadata's own
  durations and exports the same durations and tags as the
  direct export — it no longer silently drops them.
- Fixed in place: playback ignored the strip order after a
  reorder — the advance compared frame numbers, so it played
  the original order even though the strip, the frame export,
  and the sheet all followed the strip. The advance is
  position-based now, so playback follows the strip.

## 0.43 — 2026-11-13

Pixel editor — task-list item #33:

- The Image tab's pixel preview is a canvas now: click and drag
  on it to fix pixels in place, instead of round-tripping to
  another program. Six tools sit above the canvas — Pencil,
  Eraser, Fill, Eyedropper, Line, and Rectangle — with a color
  strip of one swatch per color the result actually uses, in
  first-appearance order. The editor draws with the result's own
  palette, not a color wheel. Nothing is selected by default:
  the canvas does nothing on click until a tool is chosen, and
  the pencil, fill, line, and rectangle need a color picked
  first.
- Pencil paints the picked color (a drag is one undo step, and
  fast drags interpolate so no gaps are left); Eraser paints
  transparency; Fill flood-fills the connected area of one
  color (a click on a pixel already the picked color does
  nothing); Eyedropper picks the color under the cursor into the
  drawing color (a transparent pixel has nothing to pick);
  Line and Rectangle draw on drag, previewed live and committed
  on release as one undo step. Rectangles are outline only.
- Every pixel edit is one entry on the existing undo stack, so
  the Edit menu names it ("Undo Draw", "Undo Fill", "Undo
  Erase", "Undo Line", "Undo Rectangle") and Ctrl+Z / Ctrl+Y
  work. The info line shows "(edited)" while the result carries
  edits, and undoing every edit clears it again. Export PNG and
  Save to library write the edited result.
- A control change, a preset, or a new image load re-pixelizes
  from the source, which would throw the edits away — so each
  one asks first ("Re-pixelize and lose your edits?" and the
  same question for presets and new loads), default No.
  Declining a control change puts the controls back where they
  were; declining a preset puts the picker back; declining a
  load keeps the current image and result.
- The raster operations live in a new stdlib-only module,
  `pixel_forge/editor.py` (flood fill, Bresenham lines,
  rectangle outlines, distinct colors, the eyedropper read),
  so they are tested on bare python as well as through the GUI.
  The editor covers the Image tab's result only — video frames,
  prompt candidates, and code assets are not editable yet.

## 0.42 — 2026-11-13

Installer failure traces — task-list item #32:

- Both install paths (the GUI installer and `install.sh`) check
  for internet first, before any step that downloads anything.
  An offline run stops with a plain "you need internet" message
  naming what needs it (system packages, pip, and — when asked
  for — the engine build and the model download), instead of
  failing step by step with obscure apt/pip/curl errors. The
  check is one quick request with a 10-second timeout, so a
  dead connection fails fast. The GUI installer's pip-failure
  warning lost its "(no internet?)" hedge: it now names the
  likely causes plainly. The launcher checks too, before it
  tries to download PySide6.
- The venv package is no longer hardcoded as `python3.12-venv`:
  both installers ask the system Python its own version and
  install `python3.<minor>-venv`. When the version cannot be
  detected, they fall back to the unversioned `python3-venv`
  and say so.
- The image engine install backs the old engine up before
  touching it: an existing `/opt/sd.cpp` is moved to
  `/opt/sd.cpp.bak` (replacing an older backup), and only after
  the new build succeeded — a failed build leaves the working
  engine in place, and a failed backup move stops the install
  instead of wiping. The engine install folder can be moved
  with `PIXELFORGE_SD_INSTALL_DIR`.
- Icon failures are reported, not swallowed: a failed render
  names which icons failed and why (the renderer's error is
  kept), and lands as a warning in the log and the install
  summary — the install continues and the menu entry is still
  created. The icon-cache and desktop-database updates report
  their failures the same way instead of `|| true`.
- `install.sh` verifies the install before claiming it: the
  venv python runs, `pixel-forge --version` runs, and the GUI
  imports from a fresh empty directory (the `python -c` cwd
  rule from v0.11). It prints a summary at the end — what
  failed, each with its plain fix, and whether the install is
  usable — and the same summary on a mid-way abort, via an
  ERR trap that records the failing command as a failed step
  and names it.
- `uninstall.sh --purge` now actually removes everything: the
  install folder, the image engine, and — only if you say so —
  the sprite library and the image models, which hold your
  data and are asked about one by one (default No). Without a
  terminal it keeps them and prints the way to remove them by
  hand. A plain uninstall keeps the library, models, engine,
  and install folder, and says so. (The README lists exactly
  what each one removes.)

## 0.41 — 2026-11-13

Undo — task-list item #30:

- The Edit menu has Undo (Ctrl+Z) and Redo (Ctrl+Y and
  Ctrl+Shift+Z). Each entry names the step it will do ("Undo
  Delete knight.png") and is disabled when the stack has
  nothing to undo or redo. Undo is per-window-session only:
  closing the window clears the stack, and nothing is kept
  across restarts.
- Four kinds of change are undoable, with redo for each:
  library deletes, preset deletes, keep/drop choices on the
  Video strip, and control changes on the Image, Video, and
  Prompt tabs (size, palette, colors, dither, and the preset
  selection). A preset application is one step, not one per
  control. The Video tab's fps and sheet controls are not
  undone — they have their own handlers and undoing an
  extraction is out of scope.
- A library delete moves the sprite's files to a `trash/`
  folder inside the library folder instead of unlinking them,
  so undo restores the entry (same id, same position) and its
  files. The delete becomes permanent when the undo entry
  leaves the stack: the stack holds 50 entries, and the oldest
  drops off — or the window closes. The delete confirm dialog
  stays; undo is a safety net, not a replacement for asking.
  If a new sprite took the deleted file's name while it sat in
  the trash, undo restores it under a fresh name instead of
  clobbering the new sprite.
- A preset delete is undone by saving the preset back with its
  exact settings and re-selecting it on the tab that deleted
  it. Keep/drop undo restores the previous kept set — the
  strip check states, the dimming, the counter, and the
  buttons all come back. Control-change undo restores the
  previous control values and re-pixelizes.
- The command line has no undo: the CLI's `library remove`
  still deletes permanently, as before.

## 0.40 — 2026-11-13

Recent files + session restore — task-list item #29:

- Every successful load records its file in `session.json` in the
  library folder (`pixel-forge-session`, version 1): imports,
  drops, and library loads alike. A failed load records nothing.
  The file holds the last-loaded image, the last-loaded video,
  the last-loaded code paths, and a combined recent-files list
  (most recent first, capped at ten, deduped by path, each entry
  with its kind: image, video, code, or skin).
- The File menu has a "Recent files" submenu listing the recent
  files, most recent first, each named with its kind. Picking
  one loads it into its tab exactly as if it had just been
  imported. A file that no longer exists is pruned from the list
  when picked, with one plain status-bar note — no modal. The
  submenu is disabled when the list is empty, and it rebuilds
  when it opens and whenever the session changes, so it is never
  stale.
- On startup the window restores the last-loaded image, video,
  and code into their tabs, once, after the window is shown. Each
  loads only when its file still exists; a missing file is
  skipped with a status-bar note at most, never a dialog. The
  video restores through the normal worker path, so the window
  never freezes, and nothing switches tabs — the Image tab stays
  current. A file given on the command line wins over the
  session: no restore happens then. A clip over the frame-count
  threshold still asks the extraction question on restore.
- A corrupt or wrong-shaped session file reads as empty and
  warns once in the status bar; the file itself is left alone.
  Game assets record as kind "skin" in the recent list — they
  load through the game-asset path either way, skin or texture.
  The Prompt tab is not part of session restore (its history
  already lives in `prompt-history.json`).

## 0.39 — 2026-11-13

Batch processing — task-list item #28, eight sub-items in one
release:

- `convert` takes a folder now: `pixel-forge convert DIR`
  converts every image in it (same formats as a single file),
  writing `<stem>-pixel.png` next to each input, or under
  `--out DIR` when given a directory. One bad file is reported
  on stderr and skipped; the rest still convert. Exit 1 only
  when nothing converted — a folder with no images names the
  folder.
- `code --all` renders every asset in a file, one PNG per
  asset named after the asset, into `<file-stem>-sprites` (or
  `--out DIR`). A second asset with the same name gets -2, -3.
  One bad asset is reported and skipped; `--all` with `--asset`
  is a parser error.
- The Code tab has an "Export all" button: every asset in the
  list to a chosen folder, one PNG per asset, with a status-bar
  summary naming how many exported and how many failed. It is
  disabled with no assets.
- A multi-file drop imports every supported file — code files
  all parse into the Code tab, images load into the Image tab
  in turn, videos extract in turn, each named in the status
  summary, the last one showing. Unsupported files still get
  the one plain warning.
- The `library` CLI gains `remove` (by name, or by id when
  several sprites share a name — `library list --json` shows
  the ids) and `rename` (refuses when the new name already
  exists). `export`/`import` already existed (v0.35) and are
  unchanged.
- The `presets` CLI gains `save` (name + the pixelize flags,
  refuses when the name already exists unless `--force`) and
  `delete` (by name; built-ins cannot be deleted).
  `export`/`import` already existed (v0.34) and are unchanged.
- `--json` and `--quiet` work on every command, before or
  after the command. `--json` makes the list commands emit
  machine-readable JSON (library list, presets list, code
  --list — the same fields the human output shows) and the
  other commands emit small result objects. `--quiet`
  suppresses info lines on stdout; errors still print on
  stderr, exit codes unchanged. `--json` output is never
  suppressed by `--quiet`.
- The CLI never prints a raw traceback: any unexpected error
  prints `pixel-forge: <message>` on stderr with exit 1, and
  Ctrl+C exits quietly with exit 130.

## 0.38 — 2026-11-13

Error-handling holes — task-list item #27, four sub-items in one
release:

- One corrupt candidate no longer aborts the whole pixelize
  pass: `pixelize_candidates` now tries each candidate on its
  own, skips the bad one with its reason recorded in the batch
  (`pixel_error`), and still saves the batch — the good pairs
  land as before. It returns (pairs, failures) now, and the CLI
  prints one plain stderr line per skipped candidate.
- Generating with a model that is not the pinned LCM file asks
  first (Yes/No, default No), naming the found file and the
  pinned one. The CLI keeps its existing stderr warning and
  does not stop to ask.
- A RAM pre-flight runs before generation: with less than 3 GB
  free (the model needs about 2.1 GB in memory), the GUI asks
  before starting and the CLI warns on stderr and proceeds. The
  reading is MemAvailable from /proc/meminfo, stdlib only; a
  machine that cannot report it generates with no warning.
- A pixelize or load failure on the Prompt tab now shows in the
  tab's info label — naming the candidate and the reason —
  instead of only in the status bar, where the next message
  overwrites it.

## 0.37 — 2026-11-13

Code tab controls — task-list item #26, two sub-items in one
release:

- Textures get Size, Palette, Max colors, and Dithering
  controls on the Code tab, mirroring the Image tab's — a
  texture used to render at fixed native size with a 256-color
  from-image palette and no dithering, and now a change
  re-renders it through the worker thread, so the window never
  freezes. A fresh import still starts at its native size
  (capped at 512), 256 colors, no dithering — an untouched
  texture renders exactly as before. The info line names the
  settings when they differ from those defaults, and Export
  PNG / Save to library use the current rendering.
- Skin-detection override: a 64x64 or 64x32 image is detected
  as a skin by size alone, so a non-skin of exactly that size
  used to be split into parts with no way out. "Treat as
  texture" re-renders it as a plain texture with the controls
  above; "Treat as skin" goes back to the split view with
  Export parts available. The button shows only for skin-sized
  assets, and the override resets on a new import. The info
  line says plainly which way the asset is being treated.

## 0.36 — 2026-11-13

Video guardrails — task-list item #25, five sub-items in one
release:

- The Video tab shows a frame-count estimate ("about 240
  frames") under the time range, from the clip's length
  (probed with ffprobe) and the current fps / every-Nth /
  range settings. It updates the moment a setting changes.
  When the estimate is over 500 frames, extraction asks
  Yes/No (default No) naming the count — a long clip at 24
  fps would otherwise write tens of thousands of PNGs with
  no warning. Under the threshold, nothing asks. When the
  length cannot be probed, there is no estimate and no
  confirm, never a failure.
- GIFs import as video now: the import dialog, drag-and-drop,
  and the Video tab all accept .gif, and extraction runs
  through the same ffmpeg path as any other clip.
- Dropped frames render dimmed in the strip, so kept and
  dropped read apart at a glance; re-checking a frame
  restores its bright thumbnail.
- The strip reorders by drag: drag a frame to a new position
  and the frame export, the spritesheet, and the playback all
  follow the strip order. Frame labels keep their original
  numbers, so a moved frame is still identifiable.
- Multi-select: Ctrl+click toggles frames, Shift+click picks
  a range, and "Keep selected" / "Drop selected" act on the
  selection. Keep all / Drop all work as before. No frame is
  ever pre-selected.

## 0.35 — 2026-11-13

Library depth — task-list item #24, nine sub-items in one
release:

- The Library tab now filters by kind (sprites / sheets),
  source (which tab saved it), and collection, and sorts by
  saved order, name, newest, oldest, or largest. Every filter
  composes with the search box and the tag filter.
- Tags can be edited after saving: "Edit tags" on a selected
  sprite opens a small dialog with the tags and the collection,
  pre-filled. Saving refreshes the tag and collection filters.
- Thumbnails are cached: each entry's thumbnail is built once
  and reused across refreshes, keyed by the file's size and
  mtime — typing in the search box no longer rebuilds every
  thumbnail on every keystroke. A changed file rebuilds just
  its own thumbnail.
- Sheet entries show a "Sheet" badge in the grid, so a sheet
  is distinguishable from a single sprite at a glance.
- Orphan repair: entries whose PNG was deleted outside the app
  show a "Missing" badge, and "Repair missing" lists them and
  asks Yes/No (default No) before dropping the stale index
  entries. Nothing on disk is deleted, and orphans are never
  removed on their own.
- Whole-library backup: "Export library" copies every sprite,
  every sheet's metadata, and the index to a folder; "Import
  library" adds a backup folder's sprites back, skipping
  entries already in the library and reporting the counts.
  The CLI has the same pair (`pixel-forge library export DIR`,
  `pixel-forge library import DIR`). An imported file never
  overwrites an existing one — a colliding name gets a fresh
  name instead.
- Collections: an optional collection name on each entry
  ("walk cycles"), set from the tag-edit dialog and filterable
  from the Library tab. The index format stays version 1 —
  the field is optional, and libraries saved before it existed
  load unchanged.
- Duplicate detection: sprites whose files are byte-identical
  show a "Duplicate of" line in the info panel, and "Find
  duplicates" lists the groups and offers to remove the extras,
  keeping the first of each group (Yes/No, default No).
- Loading a sheet from the library now asks which frame to
  load, listing the frames by name, with a "Load sheet" choice
  for the packed sheet. Loading a single sprite behaves
  exactly as before. The frame picker starts with nothing
  picked — "Load frame" stays disabled until a row is picked
  (Qt moves the current row to the first frame when the dialog
  opens, and that auto-set is ignored, not treated as a pick).
  Double-clicking a row loads it at once.

## 0.34 — 2026-11-13

Presets — task-list item #23, three sub-items in one release:

- Five more built-in presets, so the common sizes are one pick
  away: "Tiny 16" (16x16, PICO-8, 16 colors, dithered), "Large
  128" (128x128, from the image, 16 colors, dithered), "Tall
  32x64" and "Wide 64x32" (non-square, PICO-8, 16 colors,
  dithered), and "Game Boy 64" (64x64, Game Boy, 4 colors).
  Built-ins stay read-only, as before.
- Presets now cover the Video tab too. A preset may carry
  extract fps, preview fps, sheet fps, sheet columns, and sheet
  padding; picking it on the Video tab sets those controls, and
  "Save current as preset" on the Video tab captures them. The
  fields are optional — a preset without one leaves that control
  alone, and the Image and Prompt tabs ignore them entirely. A
  preset with a bad video field is skipped with a reason, the
  same fail-soft rule as any other bad preset. Hand-changing a
  video control drops the picker to Custom when the picked
  preset covers that control — a preset without video fields
  stays picked, since changing fps never invalidated one.
- Presets can be shared as one JSON file. Export and Import
  buttons sit under the preset picker on all three tabs; the
  file carries a format marker, the name, and the settings, and
  imports back identically. Importing a name that matches a
  built-in shadows it as "(custom)"; importing a name that
  matches an existing user preset asks Yes/No (default No)
  before replacing it in the window, and refuses plainly in the
  CLI (`pixel-forge presets export NAME --out FILE`,
  `pixel-forge presets import FILE`). A bad file refuses plainly
  and touches nothing.


Polish pass — task-list item #22, thirteen sub-items in one
release. Nothing here changes what Pixel Forge does; everything
here makes what it does easier to read, find, and trust:

- Export button contrast now meets WCAG AA: the export buttons'
  text (#e8e6e3) on their background measured 3.84:1 — under the
  4.5:1 bar. The background is now #8a4513 (5.73:1) with a
  #9a4c15 hover (4.93:1). The disabled state is unchanged:
  WCAG exempts disabled controls.
- The "Found but not rendered" box on the Code tab is taller
  (110 px, about five lines before scrolling, up from 72) and
  its heading carries a skip count — "Found but not rendered
  (3 skipped)" — so a long list reads at a glance.
- No more "(s)" programmer phrasing anywhere a user can see it:
  "7 asset(s)" is "7 assets", "1 asset" for one, in the GUI,
  the CLI, and the installer alike — via a shared plural()
  helper in pixelize.py. A test forbids "(s)" in every string
  literal in the package.
- The status bar updates on every tab switch, one plain line
  per tab saying what it shows and what to do next.
- Preview zoom now fits the pane on load — Image, Video,
  Prompt, and Code tabs alike — with a Fit button beside every
  zoom slider to return to it. A re-pixelize or a control
  change never snaps the zoom back; only a new load fits.
- The Library tab shows display labels, not stored keys: a
  sprite's info reads "Palette: From image" and "From: Skin",
  not "image" and "skin". Unknown keys still show as-is rather
  than vanishing.
- The disabled Export parts button's tooltip now says WHY it
  is disabled — "Load a Minecraft skin to export its parts"
  before anything is loaded, "Only Minecraft skins have parts
  to export" for code or a texture — instead of only describing
  what the button would do. (This Qt build shows tooltips on
  disabled widgets; verified live, so no workaround was needed.)
- Every error/warning dialog's title says what failed —
  "Could not import video", "Generation failed", "Batch folder
  missing" — instead of the generic "Pixel Forge", and messages
  start with a capital letter, via a shared warn_dialog()
  helper. The two overwrite/regenerate questions got real titles
  too ("Overwrite frames?", "Generate a new batch?").
- The model download is one click away: an "Open download
  page" button under the Prompt status line, visible only while
  no model is found, opening the pinned model's Hugging Face
  page (MODEL_URL, the same URL the installer downloads from).
- A prompt character counter sits under the prompt field —
  "N / 1000", turning warning-orange past the limit, which is
  the same MAX_PROMPT_LEN validate_prompt() enforces.
- Consistent export filename defaults: every export dialog
  defaults to a filename next to the source file; with no
  source file it defaults to the last-used export folder,
  remembered in export-folders.json in the library folder
  (fail-soft if unreadable). The prompt keeper and library
  exports use the last-used folder — the batch folder is
  internal storage and the library folder is the store, so
  neither is a sensible default.
- The spritesheet preview dialog's sheet no longer sits hard
  against the scrollbar: 8 px of breathing room around it.
- The window title shows the version: "Pixel Forge 0.33",
  from __version__, never hardcoded.
- Fixed in place while polishing: the preset button row (Save
  current as preset + Delete preset, side by side) measured
  269 px at the dark stylesheet's button padding — wider than
  the control column's 252 px viewport whenever the scrollbar
  shows — so the whole column overflowed and the right edge of
  every widget clipped (the new counter read "0 / 10", the
  Prompt status lines broke mid-word). The two buttons now use
  slimmer horizontal padding, the row is 237 px, and everything
  fits. Every earlier screenshot ran without the stylesheet,
  where the default padding is smaller and the row fit — which
  is why the clip was never seen before. A test pins the row
  against the real viewport width, with the stylesheet applied.

## 0.32 — 2026-11-13

Shortcuts + menus + help — task-list item #21:

- Keyboard shortcuts, working from anywhere in the window:
  Enter in the prompt field starts a generation (the same as
  the Generate button — other fields keep their own Enter
  behavior); Ctrl+O imports for the current tab (image, video,
  or code files; the Prompt tab has nothing to import, and the
  Library tab takes you to the Image tab, since it has no
  import of its own); Ctrl+S exports for the current tab
  (sprite, frames, keeper, code asset, or the selected library
  entry — a silent no-op on a tab with nothing to export);
  Ctrl+1..5 switch tabs in order (Image, Video, Prompt, Code,
  Library). Shortcuts do not fire while a modal dialog is open.
- A menu bar: File has Import (Ctrl+O) and Export (Ctrl+S),
  mirroring the shortcuts; Help has About Pixel Forge (the
  version, read from the package so it can never drift), What
  the Code tab detects (pixel maps — int, hex, RGB, and char
  rows — palettes, and game assets, with the honest limits:
  code is never run, maps cap at 512 x 512, skins are detected
  by size only), and Library location (the actual folder, with
  an Open folder button).
- Every control group on all five tabs now carries a one-line
  tooltip saying what it does — 84 tooltips in all, up from 9.
  A test walks the window and pins the rule: every button,
  combo, spin box, slider, checkbox, text field, and list must
  have a non-empty tooltip.

## 0.31 — 2026-11-13

Prompt iteration — task-list item #20, eight sub-items in one
release:

- The keeper's seed shows under the Candidate preview
  ("Seed: 265905322") — the number that reproduces that exact
  picture. Hidden until there is a keeper.
- Generation history: GUI batches now live in
  `~/pixel-forge-library/batches/` instead of a temp dir the
  next generation deleted, and `prompt-history.json` in the
  library folder records each batch (prompt, negative, seeds,
  keeper, timestamp, batch dir, steps, cfg, size), capped at
  50 entries. The History list on the Prompt tab reopens a
  past batch — candidates, keeper, prompt, negative prompt,
  and generation settings all come back. A batch whose folder
  is gone is marked "(batch folder missing)" and warns instead
  of crashing. A corrupt history file reads as empty and warns
  once in the status bar; startup never breaks on it, and the
  file is left alone. The CLI's `--out` behavior is unchanged.
- Elapsed time: the progress bar reads "Generating… 1 of 3 —
  0:42" while a run is in flight (ticking once a second), and
  the status bar reports the total time when a batch lands
  ("3 candidate(s) ready — click one to keep it (took 1:23)").
- Regenerate one re-rolls a single candidate — the one selected
  in the strip, or the keeper when nothing is selected — with a
  fresh seed. The new picture is generated into a temp file and
  only replaces the old one on success, so a failed or
  cancelled re-roll leaves the original untouched; the other
  candidates and the keeper (unless it was the one re-rolled)
  stay. Disabled with no candidates.
- More like this one generates a new batch from the keeper:
  the same prompt and negative prompt, seeds keeper+1, +2, +3.
  It goes through the same Re-Generate confirm as Generate.
  Disabled with no keeper.
- Prompt history: past prompts are remembered across sessions
  (in prompt-history.json, most recent first, no duplicates,
  capped at 20) and the Prompt history combo offers them back
  — picking one fills the prompt field.
- Negative-prompt presets: Default (the pre-filled text), No
  text or watermark, Clean background, No people. Picking one
  fills the negative-prompt field; typing by hand reads as
  Custom in the combo.
- Generation settings on the Prompt tab: steps (default 4),
  CFG scale (default 1.5), and generated image size (default
  512 px) — the LCM pins are the defaults, the controls let
  the user change them, and the chosen values flow through to
  the sd-cli command. The CLI `prompt` command gains the same
  three as `--steps`, `--cfg`, and `--gen-size` (`--size` on
  that command is already the pixelized output size).
- The Re-Generate confirm still asks before replacing the
  candidates in the tab (Yes/No, default No), but the dialog
  now says the batch is replaced in the tab and stays in
  History — it is no longer destroyed. The v0.22 test that
  pinned the old batch dir's deletion now pins its survival.
- Fixed in passing: `set_keeper` refused to re-pick the
  current keeper ("did not generate") because it only accepted
  "pending" records. Reopening a batch and re-rolling the
  keeper both re-pick the keeper, so re-marking it is now a
  no-op instead of an error; a failed candidate still refuses.

## 0.30 — 2026-11-13

The B15 minor group — task-list item #19, eleven small fixes in
one release:

- The negative-prompt field is scrolled to the start
  (`setCursorPosition(0)` after the default text): it used to
  show the tail of "blurry, deformed, distorted, low quality,
  watermark", reading as a typo ("eformed, distorted…"). The
  prompt field itself has no pre-filled text (a placeholder
  instead), so it is the only field that needs it.
- The Code tab info label showed the color count twice for
  palette assets ("3 colors" in the header and again as the
  detail line). The duplicate line is dropped; every other
  detail ("int rows, …") stays.
- Exporting frames into a folder that already holds
  frame_001.png etc. asks first (Yes/No, default No) instead
  of overwriting silently; declining leaves the files
  untouched. The CLI `frames` command keeps its current
  behavior — no prompt on the command line.
- Drag-and-drop: drag-enter rejects files Pixel Forge cannot
  import (a .zip no longer gets a drop cursor and then a
  warning box), and a multi-file drop imports every supported
  file instead of only the first — code files all go to the
  Code tab; the Image and Video tabs take the first of their
  kind and report the rest. Nothing is silently ignored: the
  status bar says what was imported and what was skipped.
- `find_model` picks up ANY .gguf in a model home, so a wrong
  model was used without a word. The Prompt status line now
  names the model file in use and flags it when it is not the
  pinned LCM file ("Model: found at … — not the pinned LCM
  file"), and the CLI `prompt` command prints the model it
  uses on stderr before generating. A renamed or newer LCM
  build still works — this is visibility, not a refusal.
- The installer log view is capped at 5000 lines
  (`setMaximumBlockCount`): a 30-minute cmake build used to
  append tens of thousands of lines, slowing the window and
  growing memory.
- Engine discovery agrees across languages: imagegen.py
  checked `~/sd.cpp/build/sd-cli`, a path the build never
  produces — it now checks `~/sd.cpp/build/bin/sd-cli`, the
  path install.sh already used and the real binary's home.
  The other lookup steps are unchanged.
- install.sh checks pip as well as venv, with the same plain
  failure message style.
- `have_pyside6` (the GUI installer launcher) catches OSError
  as well as ImportError, so a PySide6 whose shared library
  cannot be loaded reads as "not usable" instead of crashing
  the check.
- The launcher's pip fallback path runs `apt-get update`
  before installing python3-pip: on a stale cache the install
  could fail for a package that is right there.
- When pkexec is missing, the installer used to fail step by
  step. It now checks up front, before the first step that
  needs it: one plain message names pkexec and the fix, and
  when the system step needs admin (venv/pip missing) the
  install fails fast instead of running steps that cannot
  work. Optional steps still warn as designed, without
  repeating the pkexec message after each one.

## 0.29 — 2026-11-13

`median_cut` now validates `max_colors` before the empty-list early
return — task-list item #18 (bug B14, latent). The check used to
run after `len(distinct) <= max_colors`, so `median_cut([], 0)`
silently returned `[]` instead of failing; it is now a plain
PixelForgeError naming the value (\"max_colors must be at least 1
(got 0)\"). Same-class guard: an empty palette reaching
`nearest_color` or `quantize` used to raise a bare IndexError from
`palette[0]` — both now raise PixelForgeError naming the empty
palette, `quantize` up front so a fully transparent image fails the
same way as any other. The import of PixelForgeError into
palettes.py is lazy, inside the error branch only: pixelize
imports palettes at module level, so a top-level import would be
circular, and the hot per-pixel path never touches it. No normal
input reaches any of this — `resolve_palette` guards both paths
today — and the valid path is unchanged (a median-cut case is
pinned against the v0.28 output). `select_palette_colors` still
raises ValueError for a bad max_colors; only the B14 sites were
changed.

## 0.28 — 2026-11-13

The Prompt tab's model-missing line now names both model homes —
task-list item #17 (bug B13). It used to say only
`~/pixel-forge-models/`, but `find_model` checks
`~/design-shell-models/` first, so a user following the line
downloaded a second 2.1 GB copy instead of using the shared one.
The line now reads "into ~/design-shell-models/ or
~/pixel-forge-models/", shared home first; the label wraps and its
height is sized from its own text, so the longer line needs no
layout change. Same-class audit: the installer's model-download
failure warning named only the shared home and now names both;
the imagegen missing-model message already named both (pinned by
a test); the CLI prompt error goes through that message; the
README's model line describes the installer's own download and
names no folder to put a model in; install.sh downloads into the
shared home and reports where it put the file. No lookup behavior
changed — wording only.

## 0.27 — 2026-11-13

`compute_target_size` now guards zero (and negative) source
dimensions — task-list item #15 (bug B11, latent). With
keep-aspect on, the fit divides by the source width and height,
so a 0 x 0 source raised ZeroDivisionError; it is now a plain
PixelForgeError naming the source size ("cannot size a 0 x 0
image"). The guard runs for both aspect modes. No normal input
reaches it — `load_image` rejects unreadable files and the PNG
format forbids 0-size images — so this is a guard, not a
behavior change; normal keep-aspect results are unchanged.
Checked while in the code: `texture_target_size` has no
division of its own (it returns early for images within the
cap, and its only division path goes through
`compute_target_size`), and no other size helper divides by a
source dimension.

## 0.26 — 2026-11-13

`load_metadata` now validates every frame entry at load time —
task-list item #14 (bug B10). Bad metadata used to pass here and
fail later and confusingly: a null frame raised TypeError, string
coordinates passed validation and crashed in `extract_frame`, and
out-of-bounds rects silently cut blank frames. Every rejection is
now a plain PixelForgeError naming the file, the frame (index and
name), and what's wrong with it.

- Each frame must be an object with `name` (text), `index`,
  `x`, `y`, `w`, `h` (whole numbers — a bool is not one) and,
  when present, `duration_ms` (a whole number of 0 or more).
  The sheet and frame sizes must be whole numbers of at least 1.
- Rects must lie inside the metadata's own declared sheet size:
  no negative origin, no zero-size frame, no rect ending past
  the sheet's edge. The PNG is never loaded — this stays a
  JSON-only read. A valid sheet loads exactly as before.
- Callers checked: no product code loads sheet metadata from
  disk — the GUI preview dialog builds its metadata in memory
  from the frames, the Library tab previews a sheet from its
  PNG only, the `sheet` CLI only writes metadata, and the
  library's meta copy rewrites the "sheet" field without
  interpreting frames. Nothing else needed changing.

- Tests: fourteen new B10 tests — null and non-dict frames,
  string coords, missing field and missing name, bool coord,
  out-of-bounds rect, negative origin, zero size, string
  duration, duration optional, frames not a list, string
  sheet size, and a valid hand-written sheet loading unchanged.

## 0.25 — 2026-11-13

A stray PNG in a frames folder no longer becomes frame 0 —
task-list item #13 (bug B9). `cover.png` used to sort as 0
(no number in the name) and land ahead of every numbered
frame. Frame ordering is now: names carrying a number sort
first, by that number (frame_2 before frame_10 — a number
anywhere in the name counts, so walk2.png and cover2.png are
numbered too); names with no number are kept but sort after
all numbered ones, alphabetically among themselves; a folder
with no numbered files at all keeps plain alphabetical order.

- `video.sorted_frames` is the one ordering site — the fix
  covers every path that reads frames from a folder: the
  `sheet` CLI (via `spritesheet.load_frame_dir`) and video
  extraction (ffmpeg-written frame_%03d.png files are all
  numbered, so extraction order is unchanged).
- `pixelize_frame_files` takes an already-ordered list and
  writes frame_001.png, frame_002.png, ... in that order —
  no re-sort, nothing to fix there. The GUI video and sheet
  paths use the same ordered lists, so they inherit the fix.
- Tests: seven new B9 tests — stray PNG last, a number
  anywhere counts, all-unnumbered stays alphabetical, mixed
  numbers sort numerically, frame_2 before frame_10, and
  the CLI `sheet` path end-to-end (meta frame names in
  order).

## 0.24 — 2026-11-13

The three Video tab fps controls stop overwriting each other —
task-list item #12 (bug B8). Every reload used to copy the
extraction fps into the Preview and Sheet fps controls, silently
stomping whatever the user had set there. Each control now keeps
its own value across reloads, re-pixelizes, and new imports, and
the labels say what each one is for: "Extract fps", "Preview
fps", "Sheet fps".

- GUI: `_on_video_run_done` no longer writes the run's fps into
  the preview/sheet spins. Extraction reads Extract fps,
  playback reads Preview fps (the play timer interval), and
  sheet export reads Sheet fps (the metadata fps).
- The CLI needed no change: `frames --fps` drives extraction
  only and `sheet --fps` is recorded in the metadata only —
  each command takes its own flag and neither overwrites a
  stored value.
- Tests: the old `test_sheet_fps_follows_extraction_fps`, which
  pinned the overwrite, is replaced by six B8 tests — the
  controls keep their values across a reload and a new import,
  the labels read exactly "Extract fps" / "Preview fps" /
  "Sheet fps", playback uses Preview fps, and sheet metadata
  uses Sheet fps.

## 0.23 — 2026-11-13

The Video tab's start/end range resets on a new import — task-list
item #11 (bug B7). The range used to persist across video loads, so
loading a shorter clip after a longer one could yield "no frames
extracted" with no visible reason (the old range sat beyond the new
clip's length). The range now clears to the whole clip on every new
import; the other Video settings stay put.

- GUI: `load_video` clears the start/end edits before the worker
  run starts, so the new import is never filtered by the old
  range. Empty edits are the fresh-tab default (full range). All
  import paths go through `load_video` — Import button,
  drag-and-drop, and a video file passed on the command line.
- The reset covers the range only. fps, size, palette, colors,
  dither, every-Nth, and the preset picker are the user's working
  choices and are untouched. The other per-video state already
  reset per import (keep/drop choices, playback, preview, raw
  frames), so no further fix was needed there.

## 0.22 — 2026-11-13

Re-Generate asks before discarding a batch — task-list item #10
(bug B6). Pressing Generate on the Prompt tab used to silently
destroy the previous batch, keeper included; now a batch with
candidates prompts first, and declining leaves everything
untouched.

- GUI: `_on_prompt_generate` asks "Generate a new batch? The
  current N candidate(s)[, including your keeper] will be
  discarded." (Yes/No, default No) whenever candidates exist,
  after the prompt/engine/model checks and before the old batch
  is cleaned up. Declining returns without touching the batch —
  candidates, keeper, pixel preview, and batch.json all stay.
  With no candidates, Generate runs straight away, no dialog.
- CLI: no change needed — `pixel-forge prompt` already writes
  each run to a fresh timestamped directory (`new_batch` adds a
  numeric suffix when the name exists), so it never overwrites
  an existing batch.

## 0.21 — 2026-11-13

User presets are fail-soft now — task-list item #61 (repo-audit
Top 5 #5). One invalid entry in presets.json used to drop EVERY
user preset (the load raised on the first bad one, and the pickers
fell back to built-ins only); now the bad preset is skipped, the
good ones load, and the skip is warned about where the user can
see it.

- `PresetStore._load` validates each user preset on its own and
  collects the failures in a new `skipped_presets()` list of
  (name, reason) pairs, same shape as the library's skipped
  entries. A wholly unparseable presets.json still raises, exactly
  like the library's unparseable index — only per-entry failures
  go fail-soft.
- `_save` preserves skipped entries verbatim, in their original
  positions — saving a good preset never deletes or rewrites the
  bad entry. Saving over a skipped preset's name replaces it with
  the good settings (the user fixed it).
- CLI: `pixel-forge presets list` prints one `skipped preset
  'Name': <reason>` line per bad preset on stderr and still lists
  the good ones.
- GUI: a warning label under the preset picker on the Image, Video,
  and Prompt tabs names each skipped preset and why — the old
  status-bar-only message was easy to miss, and the pickers
  silently dropping to built-ins-only looked like the presets had
  vanished. No modal dialog: a bad preset is not worth
  interrupting the user. The label hides when there is nothing to
  warn about.

## 0.20 — 2026-11-13

Folder code import is per-file now — task-list item #65 (repo-audit
Top 5 #4). One bad file in a folder used to abort the whole import
(exit 1, good assets never listed); now the good files load and each
bad file is reported with its name and reason.

- `codeinput.parse_paths` catches a per-file failure, records it in
  a new `"skipped"` list (`{"file", "reason"}`), and keeps going. A
  file that parses but defines no assets is a success, not a skip.
  When EVERY file fails it still raises: a single bad file raises
  its own error unchanged (so `pixel-forge code BROKEN.py` reads
  exactly as before), and several bad files are all named in the
  one message.
- CLI: `pixel-forge code FOLDER --list` prints one `skipped <path>:
  <reason>` line per bad file on stderr and exits 0 when at least
  one file imported; an all-bad folder exits 1 with the readable
  message. No tracebacks either way.
- GUI: the Code tab's skipped-reasons box now lists failed files
  (name + reason) alongside the found-but-not-rendered notes, and
  the status bar counts the skipped files. Loading a game asset or
  a clean folder clears the old skipped lines — no stale state.
- Fixed in passing: a Python syntax error with no line number
  (a binary file's "cannot contain null bytes") used to report
  "(line None)" — the line is left out when there is none.

## 0.19 — 2026-11-12

The pixelize core no longer needs Qt — task-list item #64 (the
real fix for repo-audit Top 5 #3, where v0.18 was only the
minimum). The CLI and the core suite now run on a bare system
python with no PySide6 at all; the GUI keeps Qt for display only.

- New `pixel_forge/image.py`: the core works on a plain pixel
  buffer (`Image` — width, height, RGBA bytes) instead of
  `QImage`. Its nearest-neighbour scaling reproduces Qt's
  `FastTransformation` sampling exactly — the mapping was probed
  against `QImage.scaled` on 4,400+ size pairs plus the boundary
  cases where a naive formula is off by one (100 -> 3 samples
  16, 49, 83 — the middle one is 49, not 50).
- New `pixel_forge/pngio.py`: a minimal pure-Python PNG codec on
  stdlib zlib, written for this release (the stdlib has no PNG
  codec). The decoder handles every color type, bit depths
  1/2/4/8/16, tRNS, all five filters, and Adam7 interlace; the
  writer emits 8-bit RGBA PNGs. New `pixel_forge/qtimage.py`
  adapts between buffer Images and QImages at the GUI's display
  boundary.
- `pixelize.py`, `spritesheet.py`, `skins.py`, `codeinput.py`,
  `library.py`, `video.py`, and `cli.py` no longer import
  PySide6. The CLI bootstrap is gone from `cli.main()` —
  `load_image` creates the QCoreApplication lazily, only when
  it takes the Qt decode path.
- `load_image` prefers Qt when PySide6 is importable, and falls
  back to the stdlib codec when it is not. That is a deliberate
  performance choice, measured: Qt's libpng decodes a 1920x1080
  frame in ~0.03 s against ~3.3 s for the pure-Python codec
  (Paeth unfiltering is ~2 MB/s in CPython — no further stdlib
  vectorization exists). Stdlib-always would have frozen the
  Image tab ~25–30 s on a 4000x3000 PNG import and stretched a
  2 s video clip import to ~50 s. The two decoders are pinned
  pixel-identical by the Qt cross-check tests in
  `tests/test_pngio.py`.
- JPG (and BMP, WebP, GIF, ...) has no stdlib decoder, so
  without Qt only PNG loads: a non-PNG input fails with a plain
  message naming the file and the fix ("Install PySide6 to load
  JPG, BMP and other formats"), never a traceback. With PySide6
  present, the Qt loader stays available for every format
  exactly as before — GUI behavior is unchanged.
- Pixel-identical before/after is proven, not assumed: 137
  reference outputs were recorded from the v0.18 Qt core
  (pixelize across sizes/palettes/dither, downscale and upscale
  pairs, sheet pack + cut-back-out, both skin layouts, texture
  pixelize, code rendering) and all 137 match from the new core
  on bare python AND under Qt. The comparison is now a
  permanent test (`tests/test_reference_outputs.py`), along
  with the downscale formula pins.
- The cross-check caught a real codec bug during the build:
  16-bit samples were reduced by keeping the high byte, but
  libpng (and Qt) scale with rounding — `(v * 255 + 32895) >>
  16`, which disagrees with truncation on a quarter of all
  values (0x00FF scales to 1, 0xFF00 to 254). pngio now scales
  via a 64 KiB lookup table.
- The suite: 466 tests with PySide6 (was 428 — new
  `test_pngio.py` with the independent-encoder codec tests and
  the Qt cross-check, plus `test_reference_outputs.py`). On bare
  python: Ran 358, OK, skipped=39 (was Ran 70, skipped=42) —
  the core tests now RUN instead of skipping; the 39 skips are
  all genuinely Qt-only (the GUI tests, the installer's widget
  tests, the cross-check, and the JPG/GIF load tests).
  `tests/test_skip_guards.py` now pins only `test_gui` as
  guarded.

## 0.18 — 2026-11-12

The test suite runs on a bare system python — task-list item
#63 (repo-audit Top 5 #3, minimum level). Ten of the twelve test
modules errored on import without PySide6, so the documented test
command failed outright (10 errors) on any machine without Qt
installed.

- Each Qt-dependent test module now guards its Qt imports at
  module level: when PySide6 is what is missing, the module
  raises `unittest.SkipTest` and discovery reports it as one
  clean skip instead of an import error. Only a missing PySide6
  skips — the guard checks the failed import's name, so a
  genuinely broken import still fails loudly instead of hiding
  behind the skip.
- The pure tests still run on bare python: the palette tests,
  the installer script tests, and the new guard tests all run
  and pass with no PySide6 at all (bare run: 70 tests, OK,
  skipped=42 — 10 module skips plus the 32 installer tests
  that need Qt).
- `test_gui.py`'s old per-class `HAS_QT` decorators are gone:
  one of its eight classes never had the decorator, so the
  module skipped nothing and errored on import anyway. The
  module-level guard covers every class and cannot be missed.
- New `tests/test_skip_guards.py` pins the behavior: it imports
  each guarded module in a subprocess with PySide6 blocked and
  asserts it skips instead of erroring.
- This is the minimum level, not the real fix: the pixelize
  core is still Qt-only, so even the CLI needs PySide6.
  Decoupling the core is task #64 (v0.19).

## 0.17 — 2026-11-12

The image engine pin is enforced and the model download is
SHA-256-checked — the core of task-list item #31 (repo-audit
Top 5 #2). `ENGINE_RELEASE` was defined in `imagegen.py` and
referenced NOWHERE: both installers cloned stable-diffusion.cpp
master HEAD, so the engine was whatever master happened to be
that day, and the 2.1 GB model download had no checksum at all.

- Both installers check the engine out at the pinned release
  (`master-1086-465adf3`, the tag the live generation was proven
  against). The GUI installer builds the clone command from
  `imagegen.engine_clone_command`, which reads the constant —
  there is no duplicated literal to drift. `install.sh` carries
  the literal tag (bash cannot import Python) and a test asserts
  it equals `ENGINE_RELEASE`, so the two can never drift
  silently. A failed checkout fails the step loudly, naming the
  release and the git exit code, and cmake never runs after it.
- Both installers download the model with curl resume (`-C -`),
  so an interrupted 2.1 GB download picks up where it stopped
  instead of restarting. After the download lands, its SHA-256
  is checked against the pinned `MODEL_SHA256` (recomputed
  2026-11-12 from the verified copy:
  `06420607…00e15`). On a mismatch the bad file is DELETED and
  the step fails loudly with the expected vs actual hash — a
  partial or corrupt download is never accepted as the model.
  A failed download leaves any partial file in place, so the
  next run resumes it.
- The rest of task 31 (disk-space pre-check, cheap steps first,
  per-step progress, Cancel mid-step, apt output on failure,
  version display, uninstall entry) is NOT in this version — it
  is task 76, a separate version.

## 0.16 — 2026-11-12

A spritesheet saved to the library no longer carries stale
metadata — task-list item #62 (repo-audit Top 5 #1). `add_sheet`
copied the sheet's metadata JSON verbatim, so the library copy's
"sheet" field still named the ORIGINAL PNG (e.g.
"walk-sheet.png") — a file that does not exist in the library
folder. The GUI path was always stale too: the temp sheet is
always called sheet.png.

- `add_sheet` now rewrites the library copy's "sheet" field to
  the PNG's name inside the library, so the JSON names a file
  that exists next to it. The rewrite happens on the library
  copy only — the original meta file stays byte-identical — and
  every other field in the JSON is preserved.
- The rewritten copy is written atomically (temp file + rename),
  like `write_sheet`. A meta that is not a JSON object is copied
  verbatim, as before — it has no "sheet" field to go stale.
- Checked the read path: the Library tab shows and loads a sheet
  from the entry's own PNG (`path_for`), never from
  meta["sheet"], so no fallback was needed for entries saved
  before this fix.

## 0.15 — 2026-11-12

A corrupt `batch.json` no longer crashes out of a GUI slot —
task-list item #9 (review bug B5). `load_batch` read the Prompt
tab's batch record with no error handling at all: a truncated
file raised a raw `JSONDecodeError`, and valid JSON with the
wrong shape sailed through the load and then raised `TypeError`
or `KeyError` in `set_keeper` — out of `_pick_prompt_keeper`
(which catches only `PixelForgeError`) or `_on_prompt_cancelled`
(which caught nothing).

- `load_batch` now raises `PixelForgeError` with a plain
  message naming the file and the problem — "prompt batch is
  unreadable: .../batch.json (Expecting ',' delimiter...)" for
  bad JSON, "prompt batch has the wrong shape: ... (no
  candidate list)" and friends for valid JSON with missing or
  wrong fields. The corrupt file is left alone: never deleted,
  never "repaired".
- `_on_prompt_cancelled` catches the error and shows it in the
  normal warning dialog; the keeper slot already caught
  `PixelForgeError`, so a corrupt batch there is now a plain
  status-bar message. Either way the window stays alive and
  usable.
- `save_batch` is atomic: the full content goes to a temp file
  in the same directory, is flushed + fsynced, then
  `os.replace` moves it over `batch.json`. A crash or failure
  mid-save leaves the previous `batch.json` intact — never a
  half-written file — and the temp file is cleaned up.
- Same-class audit: the spritesheet metadata write
  (`write_sheet`) also went straight to its final path, so it
  is atomic now too. The library index already raised
  `PixelForgeError` on an unparseable file and already saved
  atomically (unchanged); presets.json's first-invalid-preset
  problem is task 61, untouched here.

## 0.14 — 2026-11-12

The ffmpeg failure message reads like English now — task-list
item #8 (review bug B3). When ffmpeg could not read a video,
the error dialog was supposed to show the last 3 lines of
ffmpeg's output, but the code joined the lines into one string
and then sliced `[-3:]` off the string — the last 3
characters — and joined those with "; ", so the dialog read
`ffmpeg could not read not-a-video.mp4 — p; u; t`.

- The slice now applies to the list of lines before joining,
  so the dialog shows the last 3 non-blank lines of ffmpeg's
  output, in order, each on its own line.
- Fewer than 3 lines of output show in full; empty output
  leaves no detail at all — just "ffmpeg could not read X",
  no meaningless fragment.
- Same-class audit: the image-engine failure path
  (`imagegen.py`) already slices the list of lines, and the
  installer streams output without trimming, so no other
  instance of this defect exists.

## 0.13 — 2026-11-12

The empty Library tab is no longer a void — task-list item #7
(review bug B1). The preview pane was supposed to read "Select a
sprite to preview it" when nothing was selected, but clearing the
selection set the text and then set a null pixmap, and a pixmap —
even a null one — wipes the label's text, so the pane showed
blank.

- The clear-selection order is fixed (pixmap cleared first,
  text set after), so the preview pane reads "Select a sprite
  to preview it" whenever nothing is selected.
- The grid area now shows a centered "No sprites yet" label
  while the library is empty. It disappears as soon as sprites
  exist and comes back when the last sprite is deleted. An
  unreadable library still shows the error in the count label
  instead — the label never claims an unreadable library is
  empty.

## 0.12 — 2026-11-12

Nothing selected by default, ever — task-list item #6. The
ffmpeg option used to be pre-selected in both installers, so
an install went ahead and installed ffmpeg (sudo + download)
unless the user noticed and opted out.

- The GUI installer's "Install ffmpeg for video support"
  checkbox is now unticked by default. Ticking it installs
  ffmpeg exactly as before; the image-engine checkbox was
  already unticked and stays that way.
- The terminal installer's ffmpeg prompt now reads `[y/N]`
  and an empty answer means no — an explicit yes still
  installs ffmpeg exactly as before.
- The same default is fixed one layer down: a bare
  `InstallWorker` or `InstallContext` no longer installs
  ffmpeg either, so no caller can trigger the install
  without the user's choice. The window passes the checkbox
  state explicitly, so GUI behavior is unchanged apart from
  the default.
- The rest of the install surface was audited for the same
  violation and is clean: the image engine is opt-in in both
  installers (`--with-image-engine` / unticked checkbox),
  the uninstaller's `--purge` is explicit, and `run.sh`
  offers no options at all.

## 0.11 — 2026-11-12

A failed install no longer leaves a dangling launcher and an
enabled Launch button — task-list item #5, weakness W5 of the
v0.6 internal review. The file step used to run regardless of
whether the packages step failed, so a broken install still
wrote a menu launcher pointing at a venv that could not start,
and the Launch button trusted the launcher's existence instead
of checking the GUI actually imports.

- The file step is now gated on the packages step: when
  packages fails, the launcher, .desktop file, and menu entry
  are not written at all, and the step list shows the file
  step as "skipped" with the reason in the log. The installer
  ends in a clear failure state naming the failed step.
- Launch is now gated on a real check: the installer runs the
  venv's own Python with `import pixel_forge.gui` (from a
  fresh empty directory, so the import cannot pass from the
  installer's own folder) and enables Launch only when that
  import succeeds. When it fails, Launch stays disabled and
  the installer says why. A previous install that still works
  keeps Launch available even when a re-run fails partway.
- No other installer behavior changed: per-step results,
  warn-never-refuse on optional steps, the PySide6 core
  verification, and re-runnability are all as before.

## 0.10 — 2026-11-12

One malformed library entry no longer bricks startup — task-list
item #4, weakness W4 of the v0.6 internal review. A single entry
in library.json missing a field (say `name` or `file`) used to
crash the app at startup with an uncaught KeyError.

- Index entries are validated when the library loads: entries
  missing a field the window or the CLI reads (or with a field
  of the wrong type) are skipped, not fatal. The app starts with
  the good entries intact.
- The skip is warned about, never silent: the Library tab's
  count label says how many malformed entries were skipped, the
  status bar says so once at startup, and the `library list` /
  `library add` CLI commands print a warning to stderr.
- Skipped entries stay in library.json verbatim, in their
  original positions — a later save (a new sprite, a rename, a
  remove) never deletes data the load could not use. Nothing
  is lost; fix the entries by hand and they load again.
- A whole index file that is not parseable JSON still fails
  loudly, as before — this is about bad entries inside a
  readable index. No other changes in this release.

## 0.9 — 2026-11-12

Video tab freeze fixed — task-list item #3, weakness W3 of
the v0.6 internal review. Every Video tab control change used
to re-run ffmpeg extraction + the pixelize pass synchronously
on the UI thread (~9.8 s per extract-setting change and 2.9–6.3 s
per pixelize change on a 30 s clip), so dragging a slider locked
the window up on every tick.

- Extraction + pixelize now run on a worker thread (the
  PromptWorker / TextureWorker pattern), so the window stays
  responsive while a run works; the status bar says
  "Extracting frames…" or "Pixelizing…" until it lands. Import
  is async too — `load_video` returns at once and the frames
  land when the run finishes.
- Control changes debounce 300 ms: rapid changes run once,
  with the settled settings, instead of once per tick. A run
  in flight when a new change lands is superseded cleanly —
  its results are dropped by a stale guard, never stacked.
- The results are identical to v0.8: same frames, same pixels,
  same export names, same keep/drop behaviour, same loud
  refusal when ffmpeg is missing (that check stays
  synchronous, so it still fails fast). No other changes in
  this release.

## 0.8 — 2026-11-12

Texture-import freeze fixed — task-list item #2, weakness W2 of
the v0.6 internal review. A big photo imported as a game asset
used to freeze the window for minutes (21.8 s for 1024x1024,
33 s for 1920x1080, 208.8 s for 4000x3000, at ~950 MB RAM):
`pixelize_texture` ran the core at native size with 256 colors,
synchronously on the UI thread.

- Textures now cap at 512 px on the longest side (the Image tab's
  max preset), downscaled keeping the aspect ratio before the
  core runs. A 4000x3000 photo now imports in under a second.
  Textures at or under the cap are pixel-for-pixel unchanged.
- The texture path loads on a worker thread (the PromptWorker
  pattern), so the window stays responsive while it works; the
  status bar says "Loading texture…" until it lands.
- The Code tab's info line says when a texture was downscaled
  ("downscaled from 4000 x 3000 to 512 x 384") — never silently
  resized. The skin path (64x64/64x32 parts + figure) is
  untouched. No other changes in this release.

## 0.7 — 2026-11-12

Window fit — the #1 finding of the v0.6 internal review (W1).

- Every tab's control column now lives in a vertical scroll area,
  so the window is no longer forced taller than the screen: it
  opens at 1020x640 with a minimum height of ~305 px (was 872),
  and a resize to 800x600 takes effect on every tab. The Video
  column alone needed 817 px, so its Export buttons sat off-screen
  on a 1366x768 display. Every control is still in the same place
  — the tall columns just scroll. No other changes in this
  release.

## 0.6 — 2026-11-12

Item 6 of the plan: code + game-asset input.

- Code tab: import a .py / .js / .ts file (or a folder of them)
  and the pixel art the code defines is rebuilt as real sprites.
  Parsed statically — Python with ast.parse + literal_eval, JS/TS
  with a small literal parser — and NEVER executed, evaled, or
  imported, so a file cannot run anything when you import it.
  Detected: pixel maps (int rows with a palette from the file or
  PICO-8 colors by default, hex rows, RGB rows, character rows
  with a legend dict), and palettes (flat color lists or dicts of
  colors). Each asset shows its variable name, kind, size, and a
  preview; Export PNG and Save to library work like the other
  tabs. Anything found but not renderable (art computed at run
  time, draw-call specs, character rows with no legend, ragged
  rows) is listed with a plain reason — nothing is faked. The
  README documents exactly what is and is not detected.
- Game assets: Import game asset in the Code tab loads a
  Minecraft skin (64x64 new format or 64x32 classic, detected by
  size) and splits it into its parts — head, hat, body, jacket,
  arms, sleeves, legs, pants — plus the combined 16x32 figure
  with overlays composited. Classic skins get mirrored left limbs.
  Export parts writes one PNG per part plus figure.png. Any other
  image pixelizes as a texture through the Item 1 core at its
  native size, with a note saying so.
- CLI: `pixel-forge code FILE --list` lists the assets found,
  `pixel-forge code FILE --asset NAME --out PNG` renders one,
  `pixel-forge skin FILE --out DIR` extracts a skin's parts.
  No assets found, unknown asset, or not a skin all fail with a
  readable message and exit 1, no traceback.
- Library sources now include "code" and "skin" for saves from
  the Code tab.
- Fixed in place (verification catch): int maps indexed a palette
  from the file 0-based (value 1 was the SECOND color) while the
  PICO-8 default path was 1-based (value 1 the first) — one
  function, two conventions. Worse, a map using every color of
  its palette failed the coverage check and silently fell back
  to PICO-8 colors. File palettes are now 1-based like the
  default: 0 transparent, 1 the first color, and a full-range
  map keeps its palette.
- Fixed in place (verification catch): the Code tab's info
  label wrapped its text but the layout gave it too little
  height, so the text overflowed into the controls below — the
  same defect as the Prompt status label in v0.3, fixed the
  same way (minimum height from the label's own
  heightForWidth). The "Found but not rendered" list lives in
  a scroll box instead: sizing it to its full text overflowed
  the column and squeezed the Zoom row and info label out of
  view entirely. Also "1 colors" now reads "1 color" in the
  asset info line.

## 0.5 — 2026-11-12

Item 5 of the plan: library + presets.

- Library: save sprites from the Image tab (current result),
  the Prompt tab (pixelized keeper), or the Video tab (a
  spritesheet PNG + JSON pair, saved as one entry). Each save
  asks for a name + optional tags. Storage is plain files in
  ~/pixel-forge-library/ — one PNG per entry plus a library.json
  index (name, tags, source, size, palette, date) — so the
  folder is browsable in Nemo and nothing is locked in a
  database. PIXELFORGE_LIBRARY overrides the folder. Nothing is
  created on disk until the first save.
- Library tab: grid of thumbnails with a search box and a tag
  filter, click one to preview it big with its details, Load
  into Image tab reopens a sprite for rework, Rename, Delete
  (with a confirm — the file is removed too), Export a copy
  (a sheet exports its PNG + JSON pair). The grid re-reads the
  index whenever the tab is opened, so a CLI add shows up too.
- Presets: one picker on each of the Image, Video, and Prompt
  tabs. A preset is size + palette + max colors + dither +
  keep-aspect — one pick sets all five controls at once, and
  changing a control by hand drops the picker back to Custom.
  Save current as preset stores the current controls under a
  name; Delete preset removes a saved one (with a confirm).
  Three built-ins ship read-only: Game Boy 32 (32x32, gameboy,
  4 colors, no dither), PICO-8 64 (64x64, pico8, 16 colors),
  Detailed 64 (64x64, from-image palette, 16 colors). User
  presets live in presets.json in the library folder, so they
  travel with it; a user preset may share a built-in's name —
  it gets its own slot (shown as "Name (custom)") and never
  overwrites the built-in.
- CLI: `pixel-forge library list [--tag X]`,
  `pixel-forge library add FILE --name X [--tags a,b]`,
  `pixel-forge presets list`. Bad input fails with a plain
  message and exit 1, no traceback.
- Fixed in place (verification catch, pre-existing since v0.1):
  a named palette at fewer than its full colors used to be cut
  by index, which could throw away the exact colors the image
  needed — a green-and-red picture on PICO-8 at 4 colors came
  out a single flat grey. The palette now keeps the entries the
  image actually uses most.
- Fixed in place (verification catch, pre-existing since v0.1):
  dithering was Floyd-Steinberg error diffusion, whose feedback
  loop runs away on tiny palettes — flat red on Game Boy came
  out 95% lightest shade, worse than no dithering at all.
  Dithering is now ordered (Bayer) thresholds: a stable
  crosshatch pattern that cannot drift, and the classic
  pixel-art look besides.

## 0.4 — 2026-11-12

Item 4 of the plan: spritesheets + animation export.

- Pack the Video tab's kept frames into one spritesheet PNG +
  a metadata JSON (`pixel-forge-spritesheet`, version 1 — sheet
  size, frame size, fps, and a frames array with x, y, w, h,
  duration_ms, and source name, documented in the README). A
  game reads the JSON, cuts the frames out of the PNG, and plays
  them — nothing to guess.
- Layout: left to right, top to bottom; columns are Auto
  (square-ish grid) or a fixed count; padding is the gap between
  frames only, so frame 0 always starts at (0, 0); the sheet
  background, padding gaps, and unused cells in a partial last
  row are all transparent.
- Video tab Spritesheet section: columns, padding, and sheet fps
  controls (sheet fps follows the extraction fps), Preview
  spritesheet opens a dialog showing the whole sheet and playing
  the animation cut back out of it, Export spritesheet writes
  the PNG + JSON pair. Both buttons follow the kept frames —
  drop all and they disable, like Export frames.
- CLI: `pixel-forge sheet DIR --out sheet.png --meta sheet.json
  [--cols N] [--padding N] [--fps N]` packs a folder of
  same-size PNGs. Empty folder, missing folder, or mixed frame
  sizes fail with a plain message and exit 1, no traceback.
- Fixed in place (verification catch): a mixed-size sheet error
  used to name frames by index ("frame 1") instead of by file —
  it now names the odd file ("b.png is 16 x 16"), so the user
  knows exactly which frame to fix.
- Fixed in place: the Prompt tab status label could be 5 px
  short of its wrapped text in the sandbox (63 px given, 68
  needed) because its height was computed with a QTextDocument
  whose wrapping differs from the label's. The height now comes
  from the label's own heightForWidth at 230 px.

## 0.3 — 2026-11-12

Item 3 of the plan: prompt to sprite, with a local image model.

- Prompt tab in the window: prompt + negative prompt, Generate
  makes 3 candidates (different seeds), click one in the strip to
  keep it, pixelize it with the same size/palette/dither controls
  as the Image tab, export a transparent PNG. Generation runs in
  a worker thread with progress and Cancel — a minutes-long CPU
  run never freezes the window.
- Engine: stable-diffusion.cpp + LCM_Dreamshaper_v7-f16.gguf
  (2,135 MB, 4-step LCM, 512x512, cfg 1.5), ~2.3 GB RAM while
  generating. The model home is shared with the Design Shell
  (~/design-shell-models/ first), so a model already pulled for
  the shell is reused — no second download. PIXELFORGE_SD_CLI
  and PIXELFORGE_SD_MODEL override the search.
- Missing engine or model = a loud refusal with the exact fix,
  nothing faked. A status line on the Prompt tab shows the engine
  and model state (found/missing + paths).
- Every generation writes batch.json next to the candidates
  (prompt, negative, seeds, engine, model, keeper), so a keeper
  is reproducible.
- CLI: `pixel-forge prompt "a knight" --out DIR` with `--count`,
  `--negative`, and the same `--size`/`--colors`/`--palette`/
  `--dither` flags as convert — 3 candidates + pixelized versions
  in the folder.
- Installer: `bash install.sh --with-image-engine` builds the
  engine from source (the prebuilt binary needs glibc 2.43; Mint
  ships 2.39) and downloads the model; missing git/cmake/g++
  stops with the plain apt line. The GUI installer offers the
  same as an optional checkbox (off by default — it is a long
  build plus a 2.1 GB download).
- Live generation is NOT proven in this build's sandbox: no
  engine or model was present there, so verification used a stub
  engine plus full missing-engine/missing-model tests. The first
  real generation on Joshua's PC (after the model pull) is the
  proof that still matters.

## 0.2 — 2026-11-12

Item 2 of the plan: video to sprite frames.

- Frame extraction with the ffmpeg CLI: mp4/webm/mkv/mov/avi and
  whatever else ffmpeg reads. fps selector (2/4/8/12/24), keep every
  Nth frame, optional start/end time range. If ffmpeg is missing,
  video import refuses loudly with the exact fix
  (`sudo apt install ffmpeg`) — image import still works.
- Every kept frame pixelizes through the Item 1 core with the same
  size/palette/dither controls. No duplicated pixelizer.
- Video tab in the window: import video, frame strip with thumbnails
  and keep/drop checkboxes (plus Keep all / Drop all), animation
  preview with play/pause, playback fps, and loop, export of the
  kept frames as numbered PNGs (frame_001.png, ...). No spritesheet
  packing — that is Item 4.
- CLI: `pixel-forge frames VIDEO --fps 8 --out DIR` with `--every`,
  `--start`, `--end`, and the same `--size`/`--colors`/`--palette`/
  `--dither` flags as convert.
- Installer offers ffmpeg as an optional step (checkbox, on by
  default). A failed ffmpeg install is a warning, never a failure.

## 0.1 — 2026-11-12

First release. Item 1 of the plan: image to pixel sprite core, no AI.

- Core pixelizer (Qt-only, no Pillow): load PNG/JPG/BMP/WebP/GIF
  (first frame) and whatever else QImage reads, downscale first with
  nearest-neighbour sampling, then quantize in pure Python.
- Sizes: presets 16, 32, 48, 64, 128, custom width/height, keep-aspect
  fit.
- Palettes: max colors 2–256, Floyd-Steinberg dithering on/off,
  built-in PICO-8 (16), Game Boy (4), grayscale (16), plus
  from-image median-cut.
- Transparency preserved: alpha-0 pixels stay transparent and are
  excluded from the palette; other pixels keep their original alpha.
- Native Qt GUI (dark theme): import button and drag-and-drop, size /
  palette / dither controls, before/after preview side by side with
  zoom (1x–16x) and a checkerboard behind transparent areas, live
  re-pixelizing, Export PNG.
- CLI: `pixel-forge convert` with `--size`, `--colors`, `--palette`,
  `--dither` / `--no-dither`, `--out`, plus `--help` and `--version`.
- Release packaging: pixel-flame icon (SVG + PNGs), Qt GUI
  double-click installer with launch button, `install.sh` fallback,
  menu launcher, uninstaller.
- 69 tests green (core, palettes, CLI, GUI offscreen, installer
  dry-run).
