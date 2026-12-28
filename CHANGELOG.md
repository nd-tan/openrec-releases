# Changelog

All notable changes to OpenRec are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and version numbers follow
[Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH`.

- **MINOR** (0.x.0): new features.
- **PATCH** (0.0.x): bug fixes and small adjustments only.
- Every release has a git tag `vX.Y.Z`, a GitHub Release and an installer
  `OpenRec_X.Y.Z_x64-setup.exe`. The version shown in the app (bottom of the sidebar), in the
  installer, in the tag and in this file is always the same.

How to write it: add new changes under **[Unreleased]**. Running
`scripts/release.ps1 -Bump minor -Title "…"` turns that section into
`## [X.Y.Z] - date - Title`.

## [Unreleased]

## [0.6.3] - 2026-12-28 - Screenshot area fix, much less memory in the tray

### Fixed
- Screenshot tool: the saved picture could show a different area than the frame you dragged when
  the display scaling was not the one OpenRec started with (displays with different scaling, or
  scaling changed while OpenRec was running).

### Changed
- Much less memory while OpenRec sits in the tray, and slightly less with its window open.

## [0.6.2] - 2026-12-11 - Compact screenshot toolbar

### Changed
- Screenshot toolbar is about half as wide. Pen and Highlight share one button, and so do
  Rectangle, Circle and Arrow: the button uses the last one picked, hovering shows the others.
  Size and color are one button each that opens the choices (with the text background row
  when working with text). Copy and Save remain (Enter still copies and saves).
- Screenshot shortcuts: P pen, H highlight, R rectangle, O circle, A arrow, T text, E eraser,
  V move / resize.

## [0.6.1] - 2026-12-11 - Selected apps privacy fixes, faster screenshot tool

### Changed
- Screenshot tool opens about twice as fast (about 0.4 s instead of 0.7 to 0.9 s): its window
  is kept ready in the background, and the screen picture is passed to it compressed.

### Fixed
- Selected apps mode: programs opened from a selected app are no longer recorded with it.
  With File Explorer selected, everything started from it (a terminal, a browser, OpenRec
  itself) used to show in the video.
- Selected apps mode: minimizing or restoring a window that is not recorded no longer shows
  its content in the video while Windows animates it to or from the taskbar.
- Selected apps mode: with the time overlay off, the on-screen timer left a black box in the
  video over the recorded app (it was counted as a window covering the app).
- Recordings: the list no longer breaks up in a small window. Long names are cut with "…"
  (full path on hover), the date sits on two lines, and the buttons become icons when space is
  short.

## [0.6.0] - 2026-12-11 - Live app list, time in video, on-screen timer, Recordings tabs, start with Windows

### Added
- **Change the recorded apps while recording** (Selected apps mode): tick or untick apps on the
  Dashboard and press **Apply**. The video continues in the same file; added apps appear and
  removed apps disappear from that moment.
- **Date, time and recording time in the video**: printed in every video, in the top-left
  corner or where you put the on-screen timer. On by default; turn it off with Settings → Video → Time overlay.
- **Timer on screen while recording**: the same see-through, rounded box as in the video, at
  the top-left of the recorded area. Drag it to move it; the video's box moves with it (the spot is remembered).
  The on-screen box itself is never captured (no black box in the video or in a shared
  screen). Settings → Video → Timer on screen (on by default).
- **Recordings: Videos and Images tabs**, with check boxes, select all and **Delete selected**
  (asks first; files go to the Recycle Bin).
- **Start with Windows** (Settings → App, off by default): OpenRec starts in the tray when you
  sign in.
- **Text background in screenshots**: when the Text tool or a text is selected, a **Bg** row
  offers no background, white, black, yellow, red or blue behind the text.

### Changed
- Screenshot tool: the toolbar is grouped (tools · size · color · text background · undo ·
  copy/save).
- Screenshot tool: the dots of a selected shape show a resize cursor (corners) or a hand
  (arrow ends) and grow under the mouse; they are easier to hit.
- Recordings: a labelled **Select all** box next to **Delete selected**.

## [0.5.1] - 2026-12-10 - Edit marks after drawing, faster screenshot tool

### Added
- **Change a mark after drawing it.** Click a rectangle, circle, arrow or text to select it:
  drag it to move it, drag the corner dots to resize a rectangle or circle, drag either end
  of an arrow to change its direction and length, click a color or size to change it, press
  Delete to remove it. A shape you just drew is selected right away. Double-click a text to
  change what it says.

### Changed
- The screenshot tool opens faster and without the screen going dark first: the window only
  appears once the frozen picture is drawn, and the dimming fades in quickly.

### Fixed
- Pressing Enter while typing a text no longer closes the screenshot tool; it only finishes
  the text.

## [0.5.0] - 2026-12-10 - Screenshots on every display, shapes and text, update check

### Added
- **Screenshot on every display.** The screenshot now freezes all displays at once: pick a
  window on any screen, drag an area across two screens, or use the new **All screens**
  button. **Full screen** takes the display the mouse is on.
- **Shapes in screenshots:** rectangle, circle / ellipse and arrow. Hold Shift for a square,
  a circle or an arrow snapped to 45°.
- **Sizes and an eraser.** Four sizes for the pen and shapes, four for Highlight; the
  **Eraser** removes any line or shape you wipe over. Undo (Ctrl+Z) also undoes erasing.
- **Text in screenshots:** pick **T Text**, click where the text should start, type, then
  Enter (Shift+Enter for a new line). Four text sizes; the eraser removes text too.
- **Check for updates.** Once a day OpenRec asks GitHub for the latest release; when there is
  a newer one, an **Update** button appears in the sidebar with the release notes, a download
  link and "Skip this version". Settings → App: turn it off or **Check now**. Nothing is
  installed automatically.
- **"Show OpenRec window" hotkey** to bring the app back from the tray. Not set by default;
  set it in Settings → Hotkeys.

### Changed
- The screenshot hotkey is now **Ctrl+Alt+S** (F12 is used by many apps). If you never
  changed it, it is switched for you; a key you chose yourself is kept.
- The cursor highlight size is now **20 px** by default (was 28 px), also switched for you if
  you never changed it.
- **Single window** recording: pick the window from a list (program and title) instead of a
  drop-down.
- The screenshot **Marker** is now called **Highlight**.
- **One OpenRec at a time.** Starting OpenRec again brings the running window forward
  instead of opening a second copy.
- The main window can no longer be made larger than its content needs (at most
  1240 × 1000) and has no maximize button.

### Fixed
- The screenshot toolbar no longer covers the mode bar at the top, for example when taking
  the full screen or an area at the top of the screen.

## [0.4.0] - 2026-12-09 - Record several apps at once

This release lets you **record only the apps you choose** instead of the whole screen, and
starts giving every build a version number.

### Added
- **"Selected apps" recording mode (record several apps at once).**
  - The running apps are listed with checkboxes, one row per program (grouped by `.exe`), with
    the window title or the number of open windows. Tick as many apps as you like.
  - Only the windows of the ticked apps appear in the video. The rest of the screen (desktop,
    taskbar, other apps) is **blacked out** or **blurred**, chosen under "Everything else".
  - The video is the size of the whole display, so dragging, moving or maximizing windows while
    recording is captured in the right place.
  - Window stacking order is respected and updated about 30 times per second: if another app
    covers a selected app, the covered part is hidden too, so nothing leaks by accident.
  - The list refreshes every 5 seconds or with the ↻ button. A ticked app that is closed stays
    in the list as "not running" and is recorded as soon as it is opened.
- **Every window opened by a selected app is recorded too**, with no extra ticks:
  - the app's main window, new windows, popups, dialogs (Open/Save file, Settings…), context
    menus and tooltips;
  - multi-process apps such as Chrome, Edge and Microsoft Teams are fully covered;
  - windows of **child programs** started by a selected app, even when they are a different
    `.exe` (picked up within 1 second of the child starting);
  - owned windows attached to a selected app's window (for example a dialog shown by another
    process).
- **Version number** shown at the bottom of the left sidebar (for example `v0.4.0`).

### Changed
- The old window recording mode is renamed **Single window**. The modes are now Full screen,
  Selected apps, Single window and Screen region.
- The app list spans the full width of the Capture panel so names are easier to read.

### Fixed
- A `settings.json` edited by hand in Notepad or PowerShell (saved as UTF-8 with BOM) used to be
  treated as corrupt, and all settings were reset to defaults. It is now read normally.

### How to use
1. Dashboard → **Mode: Selected apps**, then pick the **Display** to record.
2. Tick the apps to record under "Apps to record".
3. Choose **Everything else**: Hidden (black) or Blurred.
4. Press **Start** (or F9).

### Performance (measured on the development PC, 1920×1080, 30 fps, blur mode)
- 65-second recording: 0 dropped frames, CPU about 0.6–0.9%, RAM about 160 MB. Masking and
  blurring run entirely on the GPU.

### Known limitations
- Parts of a selected app covered by another (unselected) app are hidden too.
- One display is recorded at a time; selected apps on another display are not in the video.
- Apps running as Administrator may require running OpenRec as Administrator.
- Blur mode is a coarse blur (downscaling), enough to make text unreadable.

## [0.3.0] - 2026-12-09 - Pick the area with the mouse, Snipping-style screenshots

This release adds **picking the recording area with the mouse** and **Snipping Tool-style
screenshots**.

### Added
- **Pick the recording area with the mouse** (Mode: Screen region → "Select area…"):
  - the screen is frozen into an image and everything outside the selection is dimmed;
  - drag to draw a frame; drag inside it to **move** it; drag one of the 8 handles on the corners
    and edges to **resize** it;
  - arrow keys move the frame by 1 px (hold Ctrl: 10 px), Shift + arrows resize it;
  - preset sizes: 1920×1080, 1600×900, 1280×720, 1024×768, 854×480, 640×360, 1080×1080 (square),
    720×1280 (portrait);
  - exact X, Y, width and height can be typed in;
  - **Use this area** (or Enter) saves the area, **● Record** saves it and starts recording
    right away; Esc cancels;
  - the area is remembered for next time and can be fine-tuned under "Fine-tune (px)".
- **Snipping Tool-style screenshots** (Screenshot button, F12 or the tray menu):
  - 3 modes: **Area** (drag a region), **Window** (hover a window, click to pick it),
    **Full screen** (the display under the mouse);
  - annotate the image: **Pen** and **Marker** (translucent highlighter), several colors, **Undo**;
  - output: **Copy** to the clipboard (paste straight into Word, Teams, chat apps…), **Save** as a
    PNG in the recordings folder, or **Copy & save**;
  - shortcuts: Enter (copy & save), Ctrl+C (copy), Ctrl+S (save), Ctrl+Z (undo), Esc (cancel).

### Fixed
- The right side of the Dashboard (the Audio panel) was cut off, with a horizontal scrollbar,
  when the app window was narrow. Panels now shrink and wrap with the window width.

### Known limitations
- The area picker and the screenshot tool work on one display at a time (no selection across
  two displays).
- Mouse effects are not applied to screenshots.

## [0.2.0] - 2026-12-09 - Mouse effects

This release adds **mouse effects** to the video, so viewers can follow what you do.

### Added
- **Cursor highlight:** a translucent colored circle follows the mouse pointer. Color, radius
  and opacity are adjustable.
- **Click rings:** every mouse click sends out a ring that expands and fades at the click
  point. Separate colors for left and right clicks.
- Quick on/off on the Dashboard (Mouse effects), details in **Settings → Mouse effects**.
- Effects are drawn only into the video, never on the real screen, so they don't get in your
  way.
- Works with every recording mode (full screen, region, window), drawn on the GPU (Direct2D)
  with almost no extra CPU.

### Known limitations
- Effect changes apply from the next recording; they can't be changed mid-recording.

## [0.1.0] - 2026-12-09 - First release

The first release of OpenRec: a lightweight screen recorder for Windows 10/11 with no time
limit, no watermark, no account and no data sent anywhere.

### Added
- **Screen recording** to MP4:
  - 3 modes: full screen (pick the display if there are several), a region (typed
    coordinates), a single app window;
  - H.264 or HEVC (H.265), 15 / 24 / 30 / 60 fps, native resolution;
  - Low / Medium / High quality or a custom bitrate;
  - hardware encoding preferred (Intel Quick Sync, NVIDIA, AMD) with automatic fallback to
    software; Auto / Hardware / Software can be chosen by hand;
  - show or hide the mouse cursor in the video.
- **Audio capture:**
  - system sound (speakers/headphones) and microphone, each on/off, with device selection;
  - mixed into one AAC track (96–192 kbps) with a soft limiter against clipping.
- **Controls:** Start / Pause / Resume / Stop, a timer, clear status and errors.
- **Global hotkeys:** F9 start, F10 stop, F11 pause/resume, F12 screenshot; can be changed or
  turned off in Settings. The tray icon offers the same actions.
- **Data safety:**
  - recordings are split into segments (30 minutes by default) so a long session isn't lost
    if something goes wrong;
  - reopening the app detects an interrupted recording and marks the file as incomplete;
  - free disk space is checked before and during recording, stopping safely when the disk is
    nearly full.
- **Recordings library:** list, play, open folder, rename, delete (to the Recycle Bin).
- **Screenshots** to PNG.
- **Windows installer (NSIS):** installs for the current user, no Administrator rights needed.

### Verified
- 10-minute recording with the release build: 1 dropped frame out of 18,001, no audio gaps,
  RAM about 160 MB, CPU under 1%. Audio/video offset within ±50 ms.

### Known limitations
- Windows 10 draws a yellow border around the captured area (a Windows behavior that can only
  be turned off on Windows 11).
- Copy-protected content (DRM video, some secure windows) appears black.
- Not supported yet: AV1, MKV, output scaling, joining segments into one file, separate audio
  tracks.
- F12 may already be taken by another program; the app reports it and lets you pick another
  key.

[0.6.3]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.6.3
[0.6.2]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.6.2
[0.6.1]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.6.1
[0.6.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.6.0
[0.5.1]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.5.1
[0.5.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.5.0
[0.4.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.4.0
[0.3.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.3.0
[0.2.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.2.0
[0.1.0]: https://github.com/nd-tan/openrec-releases/releases/tag/v0.1.0
