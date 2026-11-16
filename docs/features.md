# OneTap features

What the app does in the current build (0.1.8). The [README](../README.md) is the guide
for people installing it. This page is the feature list those docs are written from.

OneTap is a Windows tray app. Closing the window leaves it running. Quit from the tray
menu. The interface is English or Bangla.

## Record

| Feature | What it does |
|---|---|
| Audio recording | Mic and meeting audio as two aligned tracks. Meeting audio can be everything you hear, or one program (for example `Zoom.exe`) so notification sounds stay out. |
| Screen recording | A monitor or one window. **Meeting** is full resolution at 30 fps. **Sharp** is full resolution at 60 fps. Hardware H.264, in 5-minute segments, joined when you stop. |
| Smaller screen recordings | After a screen recording is saved, OneTap can re-encode the video to AV1 at the same resolution, about a sixth of the size. On by default (Settings → Recording). The original goes to the Recycle Bin only after the new file checks out. Older recordings have **Make smaller** in the **…** menu. |
| Pause / resume | The paused time is not in the file. |
| Screenshots | Whole screen, the front window, or a region. The region tool freezes the screen; drag a box; Esc or a right-click cancels. The picture is saved and copied to the clipboard. |
| Level meters | While recording, a small pill shows the timer and two bars: **Me** (mic) and **Oth** (meeting audio). The pill is not in the screen recording. |
| Crash recovery | If OneTap is ended during an audio recording, the recording is still saved. Up to about a second at the end can be missing. |
| Library folder | Default `%USERPROFILE%\Videos\OneTap`. Change it in Settings. |

## Library, player and notes

| Feature | What it does |
|---|---|
| Library | Search titles, transcripts, notes and summaries, including Bangla. Filter by audio, screen or screenshots, and by tag. Rename. Delete moves the files to the Recycle Bin. |
| Command palette | **Ctrl+K** searches recordings and runs actions. |
| Player | Waveform, scrub, rewind and fast forward, speed and volume. Left/Right seek 5 seconds (Shift: 1). Up/Down change the volume. Space plays, M mutes, F is full screen. |
| Recording page | Synced transcript with speaker rename, summary with decisions and action items that jump to that moment, notes, export to Markdown, print or save as PDF. |
| Files tab | Every file of that recording. Extra files (a vocals copy, a lossless stem) can be deleted one by one. The main video and `meta.json` cannot. |
| Files page | Downloads and vocals results, outside the library, playable in OneTap. |
| Tags, retention, backup | Tags on a recording. Optional deletion of recordings older than N days (Recycle Bin). Weekly backup. **Rebuild index** if the database is lost. |
| What's new | The first launch after an update opens that version's notes. |

## Transcripts and summaries

Turn **AI analysis** off (side bar, Settings, tray, or first-run setup) and nothing is
sent. Waiting jobs pause and continue when you turn it back on. Buttons and badges hide.
Transcripts you already have stay.

| Feature | What it does |
|---|---|
| What is uploaded | Only the compressed audio of a recording you process. Video and screenshots stay on this PC. |
| Transcription | ElevenLabs Scribe v2 (default; best Bangla, with speaker labels) or Deepgram Nova-3. |
| Language | Detect English, Bangla, or both in one meeting, or force one language. Summaries are written in that language. |
| Names and terms | A list you type, so the transcript spells people, products and jargon. |
| Summaries | Claude (paid), or a free account: Gemini, Groq, OpenRouter, Cerebras or Mistral. If the chosen account is out of quota, the next one in the list takes over. |
| Styles | Standard meeting, stand-up, one-to-one, sales call. |
| Titles and tags | Written with the summary. |
| Automatic | **Send new recordings automatically** queues a new recording as soon as it is saved. |
| Cost | Shown per job. Free accounts are counted as $0. Diagnostics lists the jobs. |
| Keys | Stored in Windows Credential Manager. The interface can save or remove a key. It never reads the key back. |

Meeting transcription does not use the free Gemini or Groq accounts. Those accounts write
summaries, and Gemini and Groq also hear dictation. The steps for each key are in
[api-keys.md](api-keys.md).

## Voice dictation

Hold **Ctrl+Shift+Space** in any app, speak English or Bangla, release. The text is
pasted where the cursor is. A short tap listens hands-free until the next tap. Esc
cancels.

The clip goes to a Gemini or Groq account and is not kept. Cleanup removes fillers
(`um`, `uh`, ইয়ে, মানে), keeps the last version when you correct yourself, and adds
punctuation. Turn cleanup off to paste the raw words. Bangla can be written in Bangla
script or in Latin letters. Optional extra instructions, for example "write dates as
5 Nov". The last 50 results are listed in Settings and can be copied.

OpenRouter, Cerebras and Mistral are text-only, so they cannot dictate.

## Vocals only

Drop a song or a video. OneTap keeps the voices and removes the music, on this PC, with
no upload. It uses the graphics card when it can, otherwise the processor, in its own
low-priority process so a recording still comes first. A song becomes `name (vocals).wav`.
A video becomes `name (vocals).mp4` (the picture is copied, not re-encoded). The original
is not changed. The same action is on a recording's **…** menu.

## Compress

Drop a video (MP4, MKV, MOV, WebM or AVI). OneTap writes `name (smaller).mp4` next to it,
AV1, same resolution. The original is not changed. Several files queue, with progress and
Cancel. This is separate from "make screen recordings smaller", which runs on new screen
recordings by itself.

## Downloads

Saved under `Downloads\OneTap` unless you pick another folder.

| Kind | What it does |
|---|---|
| YouTube | A video or a playlist, as MP4 at 1080p, 720p or 480p, or as MP3. A playlist lists its videos to tick. Each video is its own download, tried up to 3 times. Play inside OneTap. yt-dlp and Deno (about 60 MB) are fetched the first time, checked against their published SHA-256, and yt-dlp updates itself at most once a day. Only YouTube links are accepted. |
| Files | `http`, `https` or `ftp`. Several connections, pause, resume, retry. An optional checksum (MD5, SHA-1 or SHA-256). |
| Torrents | Magnet links and `.torrent` files. |
| Queue | A limit on how many run at once, a speed cap, and Cancel. |
| Sort | Finished files can go into Video, Music, Compressed, Documents, Programs or Pictures. |
| Clipboard | Copy a file link or a magnet and OneTap offers to download it. |
| Browser | A Chrome or Edge extension, loaded unpacked from the folder in Settings. Pair it with the code OneTap shows. It adds **Download with OneTap** and can catch browser downloads. |
| Virus check | Off, Microsoft Defender, or another scanner's command line. |

Download only what you have the right to save.

## Time log

A week chart of recording time, a day timeline, totals by day, app or tag, and a CSV
export. Text that starts like a spreadsheet formula is neutralised, because a title can
come from something said in a meeting.

## Privacy switches

| Feature | What it does |
|---|---|
| Microphone | Mutes every capture endpoint, so other apps hear nothing. Optional enforce mode re-mutes an app that unmutes itself. Do not combine that with Privacy-Toggle's enforce mode. |
| Camera | Turns the camera off through the OneTap Helper service (the installer sets it up, one Windows prompt) or an installed Privacy-Toggle. Without either, the camera control stays disabled. If another app is using the camera, OneTap asks before closing it. |
| Alerts | A Windows notification when the mic or camera turns on or off. |
| On-screen badge | **MIC OFF** / **CAM OFF** while they are off. Clicks pass through it. It stays off the taskbar and out of recordings. Corner is selectable. |

## Around the app

| Feature | What it does |
|---|---|
| Hotkeys | Rebindable. Empty means that action has no hotkey. |
| Command line | A second launch talks to the running app: `--toggle-audio`, `--toggle-screen`, `--toggle-pause`, `--screenshot`, `--toggle-mic`, `--toggle-camera`, `--dictate`. No argument opens the window. |
| Start with Windows | Waits in the tray. |
| Theme | Light, dark, or follow Windows. |
| Language | English or Bangla, for the windows, the tray and notifications. |
| Diagnostics | Version, how fast the last recording started, AI jobs, and the recent log. **Copy for bug report**. |
| Updates | Checks [one-tap-releases](https://github.com/mehdad-hussain/one-tap-releases/releases/latest). |

## What does not leave this PC

| Stays | Leaves, and only if you asked |
|---|---|
| Video, screenshots, notes, the library database | Compressed audio of a recording you send for a transcript |
| Vocals-only processing | A dictation clip, to the Gemini or Groq account you chose, then discarded |
| Compress | The download itself, when you download a file |
| API keys (Credential Manager) | Summary text, to the summary provider, after a transcript exists |
