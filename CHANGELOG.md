# Changelog

All notable changes, newest first. Versions follow SemVer and stay equal in
`package.json`, `src-tauri/Cargo.toml` and `src-tauri/tauri.conf.json`.

## Unreleased

## 0.2.6 (2026-12-30)

### Changed
- Voice changer: a switch in the sidebar, beside Microphone and Camera. While it is on, the
  switch and the header button show the voice in use with a pulsing mark, and both are
  disabled for the moment it takes to start or stop.

## 0.2.5 (2026-12-30)

### Added
- Browser extension (1.3.0): a download button in YouTube's player. Pick 1080p, 720p, 480p,
  360p or sound only, and OneTap downloads the video you are watching.

### Fixed
- Voice changer: starting it twice at once (a double click, or the button and the hotkey)
  no longer leaves a second changer running, heard as an echo in meetings and recordings.
- Downloads: when a site only serves the browser itself (a file behind a login, such as a
  video made in a chat), the browser now keeps the download instead of OneTap failing with
  "status=403".
- Downloads: **Retry** clicked twice no longer says "GID … is not found".

## 0.2.4 (2026-12-29)

### Changed
- Voice changer: the voices are now natural. A voice model on this PC (MeanVC2) says your
  words again as a deep male, light male or female voice, in place of the pitch shifter.
  About a third of a second of delay.
- Voice changer: the header button has an arrow to pick the voice, and shows its name.

### Fixed
- Voice changer: after VB-Cable's setup, Windows no longer keeps the cable as its default
  speaker and microphone; **Use my real devices** in Settings puts them back by hand.

## 0.2.3 (2026-12-29)

### Added
- Voice changer: **Voice changer** (in the header, on the recording pill, `Ctrl+Alt+G` or
  `onetap.exe --voice-changer`) puts your microphone in a deep, thin or female voice and
  plays it into VB-Cable, so a meeting app can use it as its microphone (**Install
  VB-Cable** in Settings fetches it from VB-Audio and opens its installer). **Hear myself**
  (Settings → Voice changer) plays it to your speakers to try a voice first. A recording
  started while it is on keeps the changed voice. It never turns on by itself.

### Fixed
- Camera bubble: recording a monitor the bubble is not on now lays the camera over the
  video, as a window recording does.
- Camera bubble: the background blur keeps a face sharp in dim light, and costs less.

## 0.2.2 (2026-12-28)

### Added
- Camera bubble: **Show camera** (or `Ctrl+Alt+C`, or `onetap.exe --camera-bubble`) puts
  your camera in a round window that stays on top, so a screen recording shows you
  presenting. A monitor recording shows it where you put it; a window recording lays it
  over the bottom-left corner when the video is saved. Three sizes, a circle or a rounded
  square, a choice of camera, and a background blur that runs on this PC (MediaPipe's
  selfie segmenter). Recording never turns the camera on by itself.

## 0.2.1 (2026-12-05)

### Added
- Music remover in the browser extension (1.2.0): removes the music from YouTube videos as
  they play and keeps the voices. On every video, or from the note button in the player.
  With OneTap running and paired, the graphics card does it for better voices; without the
  app, the browser does it by itself. The audio is never saved or uploaded. Based on
  Musicless.
- The extension's popup is in English and Bangla.

## 0.2.0 (2026-12-05)

### Added
- Shield: covers people in pictures and videos, women by default, men too if you choose.
  On screen it works in any program (browsers and video players by default), with a blur,
  a mosaic, the background colour, black, white or your own colour, and it stays out of
  screenshots and recordings. Turn it on from the new Shield page, the tray or
  `Ctrl+Alt+B`. It uses Porda AI's model and runs on this PC, on the graphics card when
  it can.
- The browser extension (now "OneTap", 1.1.0) brings the Shield to web pages: pictures
  stay blurred until checked, then people are covered; videos get covers that follow them.
  It works without the app too, more slowly. Per-site off, and switches to hide short
  videos (Shorts, Reels), ads, and Facebook's suggested posts.

## 0.1.9 (2026-11-16)

## 0.1.8 (2026-11-06)

### Added
- Compress: a new page that makes any video file much smaller (AV1, same resolution). Drop
  or choose MP4, MKV, MOV, WebM or AVI files; each gets "name (smaller).mp4" next to it and
  the original is never changed. Several files queue up, with progress and Cancel.

## 0.1.7 (2026-11-06)

### Fixed
- OneTap closed by itself a moment after launch (0.1.3 to 0.1.6): a window could ask for
  data before OneTap had finished starting. The windows now open only once it has.

## 0.1.6 (2026-11-05)

## 0.1.5 (2026-11-05)

### Added
- "What's new" after an update: the first launch of a new version opens the library with
  that version's notes from this changelog.
- Downloads: save a YouTube video or playlist as MP4 (1080p, 720p, 480p) or MP3, with a
  queue, progress, cancel and play. A playlist lists its videos to tick or download one by
  one; each video is its own download, tried up to 3 times, with Retry and Retry all failed. yt-dlp and Deno are fetched on first use (checked
  against their published SHA-256) and yt-dlp updates itself daily.
- Smaller screen recordings: each new one is re-encoded to AV1 in the background at the
  same resolution, about a sixth of the size (VMAF 96.5 of a 97.5 ceiling); "Make smaller"
  for older ones. The original goes to the Recycle Bin only after the new file checks out.
- AI analysis switch (side bar, Settings, tray, first-run setup). Off: nothing is sent,
  new recordings aren't queued, waiting jobs pause, and AI buttons and badges hide.
- Vocals only: takes the music out of a video or song on this PC, offline, with an MDX-Net
  model on the graphics card or processor. Video is copied, not re-encoded. Runs in its own
  low-priority process (`onetap-vocals`), so it can never disturb a recording.
- Dark mode: light, dark or follow Windows, switched from the sidebar and remembered.
- New look: record-first layout, OneTap mark, amber waveforms on data, real waveforms on
  audio rows in the library.
- Player: our own controls with fast forward and rewind, scrubbing, speed and volume;
  Left/Right seek, Up/Down change the volume, Space plays, M mutes, F goes full screen.
- Library rows: Show in Explorer and Delete on hover. Files tab: show any file in Explorer,
  delete extra files (lossless stems and vocals copies) one by one.
- Audio recording: mic and meeting audio as two aligned stems (all system audio or one
  app's process tree), level meters, pause/resume, device hot-swap, silent-speaker
  watchdog, crash recovery at launch.
- Screen recording: a monitor or one window, hardware H.264 in 5-minute segments, joined
  and muxed with the audio at stop; "Meeting" (30 fps) and "Sharp" (60 fps) presets.
- Screenshots: whole screen, front window, or a dragged region (freeze then select), saved
  to the library and copied to the clipboard.
- Mic and camera toggles: mic mute on every capture endpoint (with an optional enforce
  mode); camera off through the OneTap helper service or an installed Privacy-Toggle.
- Library: search across titles, transcripts, notes and summaries (Bangla included),
  filters, tags, rename, delete to the Recycle Bin, rebuild index, weekly backup, retention.
- Recording page: player with waveform, synced transcript with speaker rename, summary with
  linked decisions and action items, notes editor, export to Markdown, print to PDF.
- AI pipeline: ElevenLabs Scribe v2 or Deepgram Nova-3 transcripts, Claude Sonnet 5.5
  summaries (four meeting templates), Haiku 5.5 titles and tags, persistent retrying queue,
  cost per job.
- Time log: day timeline, weekly totals per day, app or tag, CSV export.
- Settings, first-run setup, diagnostics page, rebindable hotkeys, start with Windows,
  `onetap.exe --toggle-audio` (and friends) for other tools.
- CI (Biome, tsc, Vitest, rustfmt, Clippy, cargo test) and a tagged-release workflow.

### Changed
- Settings → Camera helper is now a switch that shows whether the helper is running, and
  stops or starts it without a Windows prompt (turning it off turns the camera back on
  first). Before, a stopped helper still showed "Installed" with no way to start it again.
  If the helper process dies or is ended in Task Manager, Windows restarts it. Helpers
  installed by earlier versions show "Update helper" (one prompt) to get this.

### Fixed
- After an update OneTap restarted into the tray with no window, so it looked like it never
  came back. The library now opens on the first launch after an update.
- If OneTap can't start, it says why in a message box (and the log) instead of quietly
  exiting. Crashes are written to the log too.
- The dictation and vocals database updates no longer fail on a database that already has
  those tables (for example after running a development build on the same PC).
- Toasts sat on the content pane's scrollbar on some display scales. Their distance from the
  right edge is now measured from the actual scrollbar, with an 8 px gap.
- OneTap would not start while the camera helper service was running (for example after a
  restart, when the service starts with Windows). The mic and camera watchers now wait until
  OneTap has finished starting before they touch the tray, badge or notifications, and a
  camera helper that stops answering times out instead of holding OneTap up.

### Security
- Time log CSV: text that starts like a spreadsheet formula is neutralised, because titles
  can come from what people said in a meeting.

## 0.1.0

- Phase 0 spikes and the app shell.
