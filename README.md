<h1 align="center">OneTap</h1>

<p align="center">
  Record meetings, get notes, dictate anywhere. A Windows tray app that keeps your files on your PC.
</p>

<p align="center">
  <a href="https://github.com/mehdad-hussain/one-tap-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/mehdad-hussain/one-tap-releases?label=download&color=2ea44f"></a>
  <a href="https://github.com/mehdad-hussain/one-tap-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/mehdad-hussain/one-tap-releases/total"></a>
  <img alt="Windows 11" src="https://img.shields.io/badge/Windows-11%20x64-0078d4">
  <a href="CHANGELOG.md"><img alt="Changelog" src="https://img.shields.io/badge/changelog-read-lightgrey"></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#using-onetap">Guide</a> ·
  <a href="#api-keys">API keys</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#support">Support</a>
</p>

<p align="center">
  <img src="docs/images/library.png" alt="The OneTap library, with Record audio, Record screen and Screenshot" width="920">
</p>

One hotkey records your screen, or a meeting's audio with your voice and the other
people on separate tracks. Hold a key in any app and what you say is pasted where the
cursor is. The library keeps the recording, the transcript, the summary and your notes
together, searchable in English and Bangla.

Everything works without an account. AI is optional, uses your own keys, and can be
switched off with one click so nothing leaves the PC.

## Install

**Requirements:** Windows 11, 64-bit. WebView2 is already part of Windows 11.

1. Download **`OneTap_x.y.z_x64-setup.exe`** from the
   [latest release](https://github.com/mehdad-hussain/one-tap-releases/releases/latest).
2. Run it. It installs for the current user, so no administrator password is needed
   for the app itself. Windows asks once for approval to add the camera helper
   service. Decline it and everything except the camera switch still works.
3. OneTap opens and sets itself up in three steps: a library folder, a microphone,
   and whether you want AI. You can skip the keys and add them any time later.

OneTap lives in the tray, next to the clock. Closing the window does not quit.
Right-click the tray icon and choose **Quit OneTap** to exit.

**Updates** are automatic. OneTap checks this repository on launch and offers the new
version. The first launch after an update shows what changed. Every installer is
signed with the project's update key and verified before it is applied.

**Uninstall** from Windows Settings → Apps. Your recordings stay in the library folder.

## Features

| | |
|---|---|
| 🎙️ **Record audio** | Your mic and the meeting on two aligned tracks. Capture everything you hear, or one program such as Zoom, so notification sounds stay out. |
| 🖥️ **Record screen** | A monitor or one window, at 30 or 60 fps. Pause and resume. New recordings are shrunk to AV1 in the background, about a sixth of the size. |
| 📸 **Screenshots** | Whole screen, the front window, or a dragged region. Saved in the library and copied to the clipboard. |
| 📝 **Meeting notes** | Transcript with speakers, a summary, decisions, action items and chapters. Export as Markdown or PDF. English, Bangla, or both in one meeting. |
| 🗣️ **Dictation** | Hold a key in any app, speak, release. Fillers and false starts are cleaned up before pasting. Bangla or English. |
| 🎵 **Vocals only** | Remove the music from a song or video, on this PC, offline. |
| 🗜️ **Compress** | A much smaller AV1 copy of any video, same resolution. The original is untouched. |
| ⬇️ **Downloads** | YouTube as MP4 or MP3, ordinary file links, and torrents. Pause, resume, speed limit, optional virus scan, browser extension. |
| 🔒 **Privacy switches** | A mic mute other apps respect, a camera-off switch, an on-screen badge, and an AI switch that sends nothing. |
| ⏱️ **Time log** | Recording time by day, app or tag, with CSV export. |
| 🔑 **Your own keys** | ElevenLabs or Deepgram for transcripts. Claude, or a free Gemini, Groq, OpenRouter, Cerebras or Mistral account, for summaries. |
| 🧭 **Tray app** | Global hotkeys, command line control, start with Windows, English or Bangla, light or dark. |

The complete list for this version is in [docs/features.md](docs/features.md).

<p align="center">
  <img src="docs/images/home.png" alt="Home, with the last 7 days, a record button and dictation" width="920">
</p>

## Privacy

Video, screenshots, notes, vocals and compressed files never leave this PC. Nothing
is uploaded unless you ask for a transcript, a summary or a dictation.

| Stays on this PC | Sent only when you ask |
|---|---|
| Video, screenshots, notes, the whole library | Compressed audio of a recording you transcribe, to ElevenLabs or Deepgram |
| Vocals only, and Compress | A dictation clip, to your Gemini or Groq account, then discarded |
| API keys, in Windows Credential Manager | The transcript, to the provider you chose for the summary |
| The download, once it has finished | The download itself, while it is downloading |

**AI analysis** in the side bar, in Settings and in the tray turns every upload off.
Jobs that were waiting pause and resume when you turn it back on. Transcripts you
already made stay where they are.

There is no account, no telemetry and no server of ours. The only connections OneTap
makes on its own are the update check against this repository and, on first use of
Downloads, fetching the YouTube downloader.

## Using OneTap

### Hotkeys and command line

| Action | Hotkey | Command line |
|---|---|---|
| Start or stop audio recording | Ctrl+Alt+R | `onetap.exe --toggle-audio` |
| Start or stop screen recording | Ctrl+Alt+S | `onetap.exe --toggle-screen` |
| Screenshot | Ctrl+Alt+P | `onetap.exe --screenshot` |
| Mic on or off | Ctrl+Alt+M | `onetap.exe --toggle-mic` |
| Camera on or off | Ctrl+Alt+V | `onetap.exe --toggle-camera` |
| Dictate | Ctrl+Shift+Space | `onetap.exe --dictate` |
| Open the window | Ctrl+Alt+L | `onetap.exe` |

Hotkeys are rebindable in Settings. A second launch talks to the app that is already
running, so a Stream Deck, AutoHotkey or a scheduled task can drive it. **Ctrl+K**
opens a command palette that searches recordings and runs the same actions.

<p align="center">
  <img src="docs/images/settings.png" alt="Settings, with the default hotkeys" width="920">
</p>

### Recording

**Audio** writes two tracks: **Me** (the microphone) and the meeting. Meeting audio is
everything the default output plays, or one program such as `Zoom.exe`. While you
record, a small pill shows the timer and both levels. It is not part of a screen
recording. If OneTap is ended mid-recording, the recording is still saved.

**Screen** records a monitor or one window. **Meeting** is full resolution at 30 fps.
**Sharp** is full resolution at 60 fps. After you stop, OneTap re-encodes the video to
AV1 at the same resolution. The original goes to the Recycle Bin only after the new
file checks out. Turn this off under Settings → Recording.

**Screenshots** can be the whole screen, the front window, or a dragged region. The
region tool freezes the picture first. Esc cancels.

**Player:** Left and Right seek 5 seconds (hold Shift for 1 second). Up and Down change
the volume. Space plays and pauses, M mutes, F is full screen.

### Meeting notes

Open a recording from the library. The transcript is timed and synced to the player.
Rename a speaker once and that name is used everywhere. The summary has a short
account, key points, decisions, action items and chapters. Click a time to jump there.
Tick an action item and it stays ticked. **Export Markdown** and **Print or save as
PDF** write the summary and your notes.

Library search covers titles, transcripts, notes and summaries, including Bangla.
Tags, rename, and delete (to the Recycle Bin) are on each row. New recordings are
processed on their own when **Send new recordings automatically** is on, and each step
is visible on the row. **Retry** runs a failed step again.

### Dictation

Hold **Ctrl+Shift+Space** in any app, speak, and release. The text lands where the
cursor is. A short tap listens hands-free until the next tap. Esc cancels.

Cleanup removes fillers, keeps the last version when you correct yourself, and adds
punctuation. Turn it off to paste the raw words. Bangla can be written in Bangla script
or in Latin letters (`ami bhalo achi`). An optional instruction such as "write dates
as 5 Nov" is sent with the cleanup. The last 50 results are listed in Settings. The
sound itself is never kept.

Dictation needs a Gemini or Groq account. The other free accounts are text-only.

### Vocals only

<p align="center">
  <img src="docs/images/vocals.png" alt="Vocals only, ready for a video or audio file" width="920">
</p>

Drop a song or a video on **Vocals only**. OneTap keeps the voices and removes the
music, on this PC. A song becomes `name (vocals).wav` next to the original. A video
becomes `name (vocals).mp4` with the picture copied, not re-encoded. It uses the
graphics card when it can. The same action is on a recording's **…** menu.

### Compress

<p align="center">
  <img src="docs/images/compress.png" alt="Compress, ready for a video file" width="920">
</p>

Drop an MP4, MKV, MOV, WebM or AVI on **Compress**. You get `name (smaller).mp4` beside
it, AV1, same resolution. The original stays. Several files queue, with progress and
Cancel.

### Downloads

<p align="center">
  <img src="docs/images/downloads.png" alt="Downloads, with YouTube, files and torrents" width="920">
</p>

- **YouTube.** Paste a video or a playlist. Choose MP4 at 1080p, 720p or 480p, or MP3.
  A playlist lists its videos so you can untick some. The first visit fetches the
  downloader (about 60 MB, verified against its published checksum). Save only what
  you have the right to save.
- **Files.** An `http`, `https` or `ftp` link. Several connections, pause, resume,
  retry, and an optional MD5, SHA-1 or SHA-256 check.
- **Torrents.** A magnet link or a `.torrent` file.

Files land in `Downloads\OneTap`, or a folder you pick, and can be sorted into Video,
Music, Documents and other category folders. Copy a link or a magnet anywhere and
OneTap offers to download it. Speed limit, how many run at once, and a virus check
(Microsoft Defender or another scanner) are in Settings.

**Browser extension** for Chrome and Edge: in Settings → Downloads, open the extension
folder, then in the browser turn on Developer mode, choose **Load unpacked**, and pick
that folder. Paste the pairing code into the extension's options. Links gain
**Download with OneTap**.

### Time log

<p align="center">
  <img src="docs/images/timelog.png" alt="Time log for a week" width="920">
</p>

Recording time for the week, the day, and totals by day, app or tag. **CSV** writes a
file that opens in a spreadsheet.

### Mic and camera

**Ctrl+Alt+M** mutes every capture endpoint, so Teams, Zoom and Discord hear nothing
either. **Keep the mic muted** re-mutes an app that unmutes itself.

The camera switch needs the OneTap Helper, which the installer sets up, or an installed
Privacy-Toggle. Settings shows whether the helper is running. If another app is using
the camera, OneTap asks before closing it.

Optional Windows notifications, and a **MIC OFF** / **CAM OFF** badge that ignores
clicks, stays off the taskbar, and never appears in recordings.

### Language and appearance

The side bar switches English and Bangla (windows, tray and notifications) and light,
dark, or follow Windows.

## API keys

No keys are needed to record, screenshot, play, take vocals, compress, download, or
keep notes. Keys are only for transcripts, summaries and dictation.

| You want | Get this key | Where it goes |
|---|---|---|
| A meeting transcript, with speakers | [ElevenLabs](https://join.elevenlabs.io/api/speech-to-text) (default) or [Deepgram](https://console.deepgram.com/api-keys) | Settings → Transcripts and summaries |
| A summary, title and tags | [Claude](https://platform.claude.com/settings/keys) (paid), or a free [Gemini](https://aistudio.google.com/apikey), [Groq](https://console.groq.com/keys), [OpenRouter](https://openrouter.ai/keys), [Cerebras](https://cloud.cerebras.ai) or [Mistral](https://console.mistral.ai/api-keys) account | Settings → Summary AI |
| Dictation | [Gemini](https://aistudio.google.com/apikey) or [Groq](https://console.groq.com/keys) | Settings → Voice dictation |

Keys are pasted into Settings and stored in Windows Credential Manager. OneTap never
shows a saved key again.

**A setup that stays free:** an ElevenLabs key for transcripts (new accounts get free
credit), a Gemini account under **Writes summaries**, and a Groq account below it for
the day Gemini's quota is used up. Summary jobs fall through to the next account on
their own.

Click-by-click instructions for every provider, with what is actually free on each,
are in [docs/api-keys.md](docs/api-keys.md).

## Where your files are

Recordings are in `%USERPROFILE%\Videos\OneTap\<year>\<month>\<date>_<time>_<kind>\`,
unless you picked another library folder.

| Kind | Files |
|---|---|
| Audio | `audio.m4a`, and `peaks.json` for the waveform |
| Screen | `video.mp4`, and `thumb.jpg` |
| Screenshot | `shot.png` |

Every folder has `meta.json`. After AI runs, `transcript.json` and the summary files
join it. The lossless `mic.wav` and `system.wav` stay only if **Keep lossless WAV
files** is on.

| What | Where |
|---|---|
| Database | `%APPDATA%\com.mahadad.onetap\onetap.db` |
| Log | `%LOCALAPPDATA%\com.mahadad.onetap\logs\onetap.log` |
| Downloads | `Downloads\OneTap`, or the folder in Settings |
| Keys | Windows Credential Manager, service `com.mahadad.onetap` |

If the database is lost, **Settings → Rebuild index** rebuilds it from the folders.
Back up the library folder and you have everything.

## Troubleshooting

| What you see | What to do |
|---|---|
| A hotkey does nothing | Another app took those keys. Settings marks that row. Pick another combination. |
| The meeting bar stays flat | The meeting is on a different device. Settings → Meeting audio: name the app, or leave it as all system audio. |
| "Add your ElevenLabs API key" | Paste the key and click **Retry**. The same for Deepgram, Anthropic, or a free account. |
| Quota or 429 | Wait for the provider's reset, or add another free account. Summary jobs try the next account on their own. |
| No camera switch | The helper service is not installed. Run the installer again, then Settings → Camera helper. |
| Vocals says the model is missing | Reinstall OneTap. |
| OneTap will not start | A message box says why. The same text is in `onetap.log`. |

**Diagnostics** (bottom of the side bar) shows the version, how fast the last recording
started, the AI jobs and the recent log. **Copy for bug report** puts all of that on
the clipboard, ready to paste into an issue.

## Support

- **Bug or request:** open an
  [issue](https://github.com/mehdad-hussain/one-tap-releases/issues). Paste the
  Diagnostics text and say which version you are on.
- **What changed:** [CHANGELOG.md](CHANGELOG.md).
- **Bundled software and licences:** [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

This repository holds the installers, update files and user documentation. The
application source is kept in a private repository.
