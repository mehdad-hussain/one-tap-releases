<p align="center">
  <img src="docs/images/logo.png" alt="" width="96">
</p>

<h1 align="center">OneTap</h1>

<p align="center">
  Record meetings, get notes, dictate anywhere.<br>
  A Windows tray app that keeps your files on your PC.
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
  <a href="#screenshots">Screenshots</a> ·
  <a href="#browser-extension">Browser extension</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#using-onetap">Guide</a> ·
  <a href="#api-keys">API keys</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#support">Support</a>
</p>

<p align="center">
  <img src="docs/images/recording.png" alt="A recorded meeting in OneTap: the player with its waveform, and the summary with key points, decisions and action items" width="920">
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

**Updates** are automatic. OneTap checks the
[releases repository](https://github.com/mehdad-hussain/one-tap-releases) on launch and
offers the new version. The first launch after an update shows what changed. Every
installer is signed with the project's update key and verified before it is applied.

**Uninstall** from Windows Settings → Apps. Your recordings stay in the library folder.

## Features

| | |
|---|---|
| 🎙️ **Record audio** | Your mic and the meeting on two aligned tracks. Capture everything you hear, or one program such as Zoom, so notification sounds stay out. |
| 🖥️ **Record screen** | A monitor or one window, at 30 or 60 fps. Pause and resume. New recordings are shrunk to AV1 in the background, about a sixth of the size. |
| 🎥 **Camera bubble** | Your face in a corner of the screen while you record, like Loom: round or square, any size, with an optional blurred background. |
| 🎭 **Voice changer** | Speak in a natural deep male, light male or female voice in any meeting app, made by a voice model on this PC, switched on with one button or hotkey. Needs the free VB-Cable. |
| 📸 **Screenshots** | Whole screen, the front window, or a dragged region. Saved in the library and copied to the clipboard. |
| 📝 **Meeting notes** | Transcript with speakers, a summary, decisions, action items and chapters. Export as Markdown or PDF. English, Bangla, or both in one meeting. |
| 🗣️ **Dictation** | Hold a key in any app, speak, release. Fillers and false starts are cleaned up before pasting. Bangla or English. |
| 🎵 **Vocals only** | Remove the music from a song or video, on this PC, offline. |
| 🗜️ **Compress** | A much smaller AV1 copy of any video, same resolution. The original is untouched. |
| 🛡️ **Shield** | Covers women, men or both in pictures and videos: on screen in any program, and on web pages through the browser extension. Found on this PC. |
| ⬇️ **Downloads** | YouTube as MP4 (up to 4K), MP3 or M4A, ordinary file links, and torrents. Pause, resume, speed limit, optional virus scan. |
| 🧩 **Browser extension** | For Chrome and Edge: removes the music from YouTube videos as they play, covers people on web pages, hides Shorts and ads, and sends downloads to OneTap. |
| 🔒 **Privacy switches** | A mic mute other apps respect, a camera-off switch, an on-screen badge, and an AI switch that sends nothing. |
| ⏱️ **Time log** | Recording time by day, app or tag, with CSV export. |
| 🔑 **Your own keys** | ElevenLabs or Deepgram for transcripts. Claude, or a free Gemini, Groq, OpenRouter, Cerebras or Mistral account, for summaries. No key is needed to record. |
| 🧭 **Tray app** | Global hotkeys, command line control, start with Windows, English or Bangla, light or dark. |

The complete list for this version is in [docs/features.md](docs/features.md).

## Screenshots

The pictures on this page show OneTap 0.2.1 with sample recordings.

| | |
|---|---|
| <img src="docs/images/home.png" alt="Home: the last 7 days, recorded time per day, recordings that need attention, and recent dictations"><br>**Home.** The week at a glance, and one click to record. | <img src="docs/images/library.png" alt="The library: audio recordings, screen recordings and screenshots, with tags and a summary badge"><br>**Library.** Search titles, transcripts, notes and summaries. |
| <img src="docs/images/transcript.png" alt="A transcript with a time and a speaker name on every line"><br>**Transcript.** Timed, with speakers, synced to the player. | <img src="docs/images/library-light-bn.png" alt="The library in the light theme with the interface in Bangla"><br>**Light or dark, English or Bangla.** |
| <img src="docs/images/shield.png" alt="The Shield page: on and off, cover women or men, the cover style, sensitivity, and the programs it watches"><br>**Shield.** Covers people on screen, in the programs you choose. | <img src="docs/images/downloads.png" alt="YouTube downloads: a quality picker from 360p to 4K, MP3 and M4A, and a queue with progress"><br>**Downloads.** YouTube, file links and torrents. |

## Browser extension

OneTap comes with an extension for Chrome and Edge. It works together with the app, and
most of it also works when the app is not running.

<p align="center">
  <img src="docs/images/extension-popup.png" alt="The extension's popup: Music remover with its switches, and Shield with cover women, cover men, pictures and videos" width="330">
  &nbsp;&nbsp;
  <img src="docs/images/extension-tidy.png" alt="The extension's popup: Tidy pages with hide short videos, hide ads and clean the Facebook feed, and the pairing code for downloads" width="330">
</p>

| | |
|---|---|
| 🎵 **Music remover** | Removes the music from YouTube videos as they play and keeps the voices. On every video, or only when you press the note button in the player. With OneTap running, the graphics card does the work for better voices; without it, the browser does it by itself. The audio is never saved or uploaded. |
| 🛡️ **Shield** | Pictures stay blurred until they are checked, then the people in them are covered. Videos get covers that follow them. Turn it off for one site, and choose blur, mosaic or a colour. |
| 🧹 **Tidy pages** | Hide short videos (YouTube Shorts, Reels), hide ads on YouTube, Facebook and Instagram, and clean suggested posts out of the Facebook feed. |
| ⬇️ **Downloads** | Right-click a link and pick **Download with OneTap**. On YouTube, the download button in the player saves the video you are watching in the quality you pick. The browser's own downloads can go to OneTap too; a file that a site only gives to the browser itself stays with the browser. |

**Install it:**

1. In OneTap, open **Settings → Downloads → Browser extension** and click to open the
   extension folder. Copy the pairing code shown there.
2. In the browser, open `chrome://extensions` (or `edge://extensions`), turn on
   **Developer mode**, choose **Load unpacked**, and pick that folder.
3. Click the OneTap icon in the toolbar, paste the pairing code under **Downloads and
   the app**, and press **Save and test**. The badge at the top turns to **Connected**.

<p align="center">
  <img src="docs/images/extension-welcome.png" alt="The page shown after turning the music remover on: play any video, give it a few seconds, and use the note button to restore the original sound" width="640">
</p>

## Privacy

Video, screenshots, notes, vocals and compressed files never leave this PC. Nothing
is uploaded unless you ask for a transcript, a summary or a dictation.

| Stays on this PC | Sent only when you ask |
|---|---|
| Video, screenshots, notes, the whole library | Compressed audio of a recording you transcribe, to ElevenLabs or Deepgram |
| Vocals only, Compress, the Shield and the music remover | A dictation clip, to your Gemini or Groq account, then discarded |
| API keys, in Windows Credential Manager | The transcript, to the provider you chose for the summary |
| The download, once it has finished | The download itself, while it is downloading |

**AI analysis** in the side bar, in Settings and in the tray turns every upload off.
Jobs that were waiting pause and resume when you turn it back on. Transcripts you
already made stay where they are.

There is no account, no telemetry and no server of ours. The only connections OneTap
makes on its own are the update check against the releases repository and, on first
use of Downloads, fetching the YouTube downloader.

## Using OneTap

### Hotkeys and command line

| Action | Hotkey | Command line |
|---|---|---|
| Start or stop audio recording | Ctrl+Alt+R | `onetap.exe --toggle-audio` |
| Start or stop screen recording | Ctrl+Alt+S | `onetap.exe --toggle-screen` |
| Pause or resume | Ctrl+Alt+P | `onetap.exe --toggle-pause` |
| Screenshot a region | Ctrl+Alt+X | `onetap.exe --screenshot` |
| Mic on or off | Ctrl+Alt+M | `onetap.exe --toggle-mic` |
| Camera on or off | Ctrl+Alt+V | `onetap.exe --toggle-camera` |
| Your camera on the screen (the bubble) | Ctrl+Alt+C | `onetap.exe --camera-bubble` |
| Voice changer on or off | Ctrl+Alt+G | `onetap.exe --voice-changer` |
| Shield on or off | Ctrl+Alt+B | |
| Dictate | Ctrl+Shift+Space | `onetap.exe --dictate` |
| Open the window | Ctrl+Alt+L | `onetap.exe` |

Hotkeys are rebindable in Settings. A second launch talks to the app that is already
running, so a Stream Deck, AutoHotkey or a scheduled task can drive it. **Ctrl+K**
opens a command palette that searches recordings and runs the same actions.

<p align="center">
  <img src="docs/images/settings.png" alt="Settings, with the default hotkeys and the recording options" width="920">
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

**Voice changer.** It needs [VB-Cable](https://vb-audio.com/Cable/), a free virtual
microphone by VB-Audio (donationware). Under Settings → Voice changer, click **Install
VB-Cable**: OneTap downloads it from VB-Audio and opens its installer; click **Install
Driver** there, then restart Windows. Choose **CABLE Output** as the microphone in
Zoom, Meet or Teams. Then click **Voice changer** (in the header or on the recording
pill), or press Ctrl+Alt+G: the meeting hears you in the voice picked from the arrow
beside that button or under Settings → Voice changer (My own voice, Deep male voice,
Light male voice or Female voice), about a third of a second late. A voice model on this
PC says your words again in that voice; nothing is uploaded. **Hear myself** in Settings
plays the voice to your headphones to try it first. It never turns on by itself, and the
meeting hears silence from the cable while it is off, so pick **My own voice** to sound
like yourself. A recording started while it is on keeps the changed voice.

**Camera bubble.** Click **Show camera** (in the header or on the recording pill), or
press Ctrl+Alt+C, to put your camera in a round window that stays on top. Recording
never turns it on by itself. A monitor recording shows the bubble where you put it. A
window recording, or a recording of another monitor, places it in the bottom-left corner of the video when it is saved. Hover
over the bubble to change its size, switch between a circle and a rounded square, blur
the background, pick another camera, or close it. The blur runs on this PC. Closing the
bubble turns the camera off.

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
  <img src="docs/images/vocals.png" alt="Vocals only, removing the music from a video on the graphics card, 58% done" width="920">
</p>

Drop a song or a video on **Vocals only**. OneTap keeps the voices and removes the
music, on this PC. A song becomes `name (vocals).wav` next to the original. A video
becomes `name (vocals).mp4` with the picture copied, not re-encoded. It uses the
graphics card when it can, and a recording you start while it runs takes priority. The
same action is on a recording's **…** menu.

### Compress

<p align="center">
  <img src="docs/images/compress.png" alt="Compress, with one video done, one at 47% and one waiting" width="920">
</p>

Drop an MP4, MKV, MOV, WebM or AVI on **Compress**. You get `name (smaller).mp4` beside
it, AV1, same resolution. The original stays. Several files queue, with progress and
Cancel.

### Shield

Turn on **Shield** (or press Ctrl+Alt+B, or use the tray) and people in pictures and
videos are covered as they appear on screen: women by default, men too if you choose.
Cover with a blur, a mosaic, the background colour, black, white or a colour you pick.
**Sensitivity** trades misses against mistakes. By default it watches browsers and
video players. Choose **Everywhere except these programs** or **Everywhere on the
screen** to widen it. The covers are left out of screenshots and screen recordings,
including OneTap's own.

It runs on this PC, on the graphics card when it can. The model is Porda AI's. It
misses some people and sometimes gets the gender wrong, more in small or blurry video.

### Downloads

<p align="center">
  <img src="docs/images/transfers.png" alt="File downloads: one running on 16 connections, one finished and scanned, one paused" width="920">
</p>

- **YouTube.** Paste a video or a playlist. Choose MP4 from 360p up to 4K, or MP3 or
  M4A for the sound only. A playlist lists its videos so you can untick some. The first
  visit fetches the downloader (about 60 MB, verified against its published checksum).
  Save only what you have the right to save.
- **Files.** An `http`, `https` or `ftp` link. Up to 16 connections, pause, resume,
  retry, and an optional MD5, SHA-1 or SHA-256 check.
- **Torrents.** A magnet link or a `.torrent` file.

Files land in `Downloads\OneTap`, or a folder you pick, and can be sorted into Video,
Music, Documents and other category folders. Copy a link or a magnet anywhere and
OneTap offers to download it. Speed limit, how many run at once, and a virus check
(Microsoft Defender or another scanner) are in Settings.

### Time log

<p align="center">
  <img src="docs/images/timelog.png" alt="Time log: recorded time per day for the week, and the recordings of one day" width="920">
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

No keys are needed to record, screenshot, play, take vocals, compress, download, use
the Shield, or keep notes. Keys are only for transcripts, summaries and dictation.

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
| The extension says **Not paired** or **App not running** | Start OneTap, then paste the pairing code from Settings → Downloads into the extension and press **Save and test**. |
| YouTube still plays the music | Reload the YouTube page after turning the music remover on. Each video needs a few seconds at the start. |
| OneTap will not start | A message box says why. The same text is in `onetap.log`. |

**Diagnostics** (bottom of the side bar) shows the version, how fast the last recording
started, the AI jobs and the recent log. **Copy for bug report** puts all of that on
the clipboard, ready to paste into an issue.

## Support

- **Bug or request:** open an
  [issue](https://github.com/mehdad-hussain/one-tap-releases/issues). Paste the
  Diagnostics text and say which version you are on.
- **Every feature:** [docs/features.md](docs/features.md).
- **What changed:** [CHANGELOG.md](CHANGELOG.md).
- **Bundled software and licences:** [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Installers, update files and this documentation are published in
[one-tap-releases](https://github.com/mehdad-hussain/one-tap-releases). The application
source is kept in a private repository.
