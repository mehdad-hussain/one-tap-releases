# OneTap features

What the app does in the current build (0.2.1, browser extension 1.3.0). The [README](../README.md) is the guide
for people installing it. This page is the feature list those docs are written from.

OneTap is a Windows tray app. Closing the window leaves it running. Quit from the tray
menu. The interface is English or Bangla.

## Record

| Feature | What it does |
|---|---|
| Audio recording | Mic and meeting audio as two aligned tracks. Meeting audio can be everything you hear, or one program (for example `Zoom.exe`) so notification sounds stay out. |
| Screen recording | A monitor or one window. **Meeting** is full resolution at 30 fps. **Sharp** is full resolution at 60 fps. Hardware H.264, in 5-minute segments, joined when you stop. |
| Camera bubble | **Show camera** (in the header and on the recording pill) puts your camera in a round window that stays on top; a screen recording of that monitor shows you presenting in the corner. Drag it anywhere; on hover it changes size (small, medium, large), shape (circle or rounded square), background blur (an AI model running on this PC) and, with more than one camera, which camera. **Ctrl+Alt+C** shows or hides it. It never opens by itself when recording starts, and closing it turns the camera off. When one window, or a monitor the bubble is not on, is recorded instead, the bubble records itself and is laid round over the bottom-left corner when the video is saved (pauses included). |
| Voice changer | **Voice changer** (in the header and on the recording pill, or **Ctrl+Alt+G**) has a voice model on this PC (MeanVC2) say your words again in another voice, and plays that into VB-Cable (a free virtual microphone by VB-Audio; **Install VB-Cable** in Settings downloads it and opens its own installer), which the meeting app uses as its microphone. Voices: My own voice (unchanged), Deep male voice, Light male voice, Female voice, picked from the arrow beside the header button or under Settings → Voice changer; a change is heard after a second or two. **Hear myself** plays it to the speakers instead. About 0.3 s of delay; it uses one processor core while on. If Windows plays into the cable by default after VB-Cable's setup, **Use my real devices** in Settings puts your speakers and microphone back. It never turns on by itself. A recording started while it is on takes its "Me" track from the cable, so it keeps the changed voice. |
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

## Shield

Covers people in pictures and videos. Porda AI's model (YOLOv4-tiny, male/female),
converted to ONNX, runs on this PC: nothing is sent.

| Feature | What it does |
|---|---|
| On screen | Copies each monitor, finds people, and draws covers in a click-through window over them, in any program. 65 ms between checks while people are on screen, 500 ms after 10 s with nobody. Monitors without a watched program are skipped. |
| Who | Women (default), men, or both. |
| Look | Blur, mosaic, background colour, black, white, or a colour you pick. Rounded corners. Covers are 8 % bigger than the person. |
| Sensitivity | The lowest model score that counts as a person, 1 to 99 (default 25). |
| Programs | Only in listed programs (browsers and video players by default), everywhere except listed programs, or the whole screen. Pick from the programs open now. |
| Switch | The Shield page, `Ctrl+Alt+B`, or the tray. The page shows whether it runs on the graphics card or the processor. |
| Recordings | Covers are left out of screenshots and screen recordings. |
| Browser | The extension covers pictures (a covered copy replaces the picture), SVG pictures and videos (covers laid over them) on web pages. Pictures stay blurred until checked. OneTap finds the people; when it isn't running, the extension runs the model itself. Per-site off, its own thresholds (pictures 40, videos 55) and cover style for pictures and videos, whole-picture blur, hide all pictures. |
| Tidy pages | Extension switches, off by default: hide short videos (YouTube Shorts, Facebook and Instagram Reels), hide ads (YouTube, Facebook, Instagram), clean the Facebook feed (suggested posts, people you may know). |

Limits: the model misses some people and sometimes gets the gender wrong, more in small
or blurry video. Video covers trail by one check. A cross-site video a page can't read is
blurred whole. Facebook and Instagram rules use the English page text.

## Music remover (browser extension)

Removes the music from YouTube videos as they play and keeps the voices. It is part of
the browser extension, and is off until you turn on **Remove music on YouTube** in the
extension's popup.

| Feature | What it does |
|---|---|
| Where | `youtube.com`, in Chrome and Edge. The sound is taken as the page receives it, so nothing is downloaded twice. |
| When | On every video, or only when you press the note button in the player. The same button brings the original sound back for that video. |
| With the app | When OneTap is running and paired, its vocals model removes the music on the graphics card, for better voices. The popup says which one is working. |
| Without the app | The browser removes the music by itself (Spleeter, 2 stems). It also fills in while the graphics card is busy with a recording or a download. |
| Start | Each video waits a moment at the start, and holds instead of letting music through when the next part isn't ready. Speed changes keep the pitch. |
| Privacy | The audio is used on this PC only. It is never saved or uploaded. |

Based on [Musicless](https://github.com/ieasybooks/musicless) (MIT).

## Downloads

Saved under `Downloads\OneTap` unless you pick another folder.

| Kind | What it does |
|---|---|
| YouTube | A video or a playlist, as MP4 from 360p up to 4K, or as MP3 or M4A sound only. If a video has no such quality, the best one below it is saved. A playlist lists its videos to tick. Each video is its own download, tried up to 3 times. Play inside OneTap. yt-dlp and Deno (about 60 MB) are fetched the first time, checked against their published SHA-256, and yt-dlp updates itself at most once a day. Only YouTube links are accepted. |
| Files | `http`, `https` or `ftp`. Several connections, pause, resume, retry. An optional checksum (MD5, SHA-1 or SHA-256). |
| Torrents | Magnet links and `.torrent` files. |
| Queue | A limit on how many run at once, a speed cap, and Cancel. |
| Sort | Finished files can go into Video, Music, Compressed, Documents, Programs or Pictures. |
| Clipboard | Copy a file link or a magnet and OneTap offers to download it. |
| Browser | A Chrome or Edge extension, loaded unpacked from the folder in Settings. Pair it with the code OneTap shows. It adds **Download with OneTap**, a download button in YouTube's player (1080p, 720p, 480p, 360p or sound only, for the video being watched) and can catch browser downloads; one that the site refuses to OneTap within 3 seconds (a login or bot check) stays with the browser. The same extension carries the Shield and the music remover. |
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
| Command line | A second launch talks to the running app: `--toggle-audio`, `--toggle-screen`, `--toggle-pause`, `--screenshot`, `--toggle-mic`, `--toggle-camera`, `--camera-bubble`, `--voice-changer`, `--dictate`. No argument opens the window. |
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
| Compress, the Shield (screen and browser) and the music remover | The download itself, when you download a file |
| API keys (Credential Manager) | Summary text, to the summary provider, after a transcript exists |
