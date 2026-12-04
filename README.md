<h1 align="center"><img src="docs/images/banner.jpg" alt="Video Vacuum" width="720"></h1>

A small Windows app for saving YouTube videos. Paste a link, pick a format,
quality, name and folder, click **Download**.

It runs on your computer using [yt-dlp](https://github.com/yt-dlp/yt-dlp).
Nothing is uploaded anywhere.

**What's new:** see the [changelog](CHANGELOG.md) for what changed in each version.

## Use it responsibly

Only download videos you have the right to save: your own uploads, openly
licensed videos, or content whose owner allows it. Follow YouTube's Terms of
Service and your local copyright law. This project isn't affiliated with
YouTube or Google.

### Windows may warn you about the installer

This is expected. The installer isn't code-signed (a signing certificate costs
money every year), and every new release starts with no download history, so
Microsoft Defender SmartScreen may show **"Windows protected your PC"**. On
Windows 11, **Smart App Control** (if you've turned it on) may block it outright.

- **Where releases come from:** every release is built by the **Release**
  workflow on GitHub Actions, straight from the code in this public repository,
  not on anyone's own computer. The steps are in
  [`.github/workflows/release.yml`](.github/workflows/release.yml). From v2.1.0
  on, each release's build is listed in the repository's **Actions** tab.
- **If you're curious or concerned,** read the code here before you install, or
  ask your favorite AI to review the repository for you. Everything the app
  sends anywhere is listed in [PRIVACY.md](PRIVACY.md).
- **To run it anyway:** click **More info → Run anyway**.

## Install

**Requires Windows 10 or 11** (64-bit). Windows 7 and 8.1 aren't supported:
the window's browser engine (Microsoft WebView2), current Rust programs, and
the tools it uses all need Windows 10 or newer.

1. Download `Video.Vacuum_<version>_x64-setup.exe` (for example
   `Video.Vacuum_2.2.0_x64-setup.exe`) from the
   [Releases](https://github.com/TheMysticTurtle/video-vacuum/releases) page and run it.
   - It installs just for you (no admin prompt) and adds Video Vacuum to the Start Menu.
   - Windows may show "Windows protected your PC" because the installer isn't
     code-signed: click **More info → Run anyway**. See
     [Windows may warn you about the installer](#windows-may-warn-you-about-the-installer).
2. Open **Video Vacuum**. That's it: everything it needs comes inside the
   installer, so nothing else is downloaded. See [What's inside](#whats-inside).

## Use it

### 1. Paste a link

Paste a YouTube link (or click **Paste link**). Messy links are fine: tracking
bits like `?si=` and `&t=` are trimmed, and Shorts, `youtu.be` and mobile links work.

<p align="center"><img src="docs/images/screenshots/start.png" alt="The start screen: the Video Vacuum banner and a box to paste a YouTube link" width="560"></p>

### 2. Check the video and pick how to save it

You'll see the thumbnail, title, creator, upload date, length and views.
**Show description** opens the description. Click the title or creator to open
them on YouTube.

Pick a **Format**, **Quality**, **File name** and **Folder**, then **Download**.
You can cancel at any time; nothing half-finished is left behind.

<p align="center"><img src="docs/images/screenshots/video-loaded.png" alt="Video Vacuum with a video looked up: thumbnail, title and creator, then format, quality, file name and folder" width="560"></p>

### 3. History

**History** (top right) lists everything you've downloaded, with a search box.
- **Keep download history** turns recording on or off.
- **Clear history** empties the list (it asks first).
- **Remove** takes one entry off.
- Files you've moved or deleted are greyed out; click one to see where it used to be.
- Removing or clearing history never deletes your downloaded files.

<p align="center"><img src="docs/images/screenshots/history.png" alt="The History panel: search box, Keep download history and Clear history, and past downloads with Open, Show in folder and Remove" width="560"></p>

### 4. Settings

**Settings** (next to History) has:
- your default download folder
- the **Theme**: System, Light or Dark (System follows Windows)
- the same history controls
- **Save logs to disk**

<p align="center"><img src="docs/images/screenshots/settings.png" alt="The Settings panel: default download folder, theme, history and log options" width="560"></p>

### 5. The Log

Click **Log** in the bar at the bottom to watch what the app is doing, step by
step. If something goes wrong, yt-dlp's own words appear under the error. (Often yt-dlp needing to be updated. click update yt-dlp in the bottom bar.)
- You can keep using the app while it's open.
- Drag its top edge to resize it.
- **Copy** puts the whole log on the clipboard, for a bug report.
- The log is kept for the session only, unless you turn on
  **Settings → Save logs to disk** (kept 30 days).

<p align="center"><img src="docs/images/screenshots/log.png" alt="The Log panel docked at the bottom, listing each step of a download" width="560"></p>

### Formats

| Format | What you get |
|---|---|
| **MP4** | Most compatible: H.264 video + AAC audio up to 1080p (above 1080p YouTube only offers VP9/AV1) |
| **WebM** | VP9/AV1 video + Opus audio |
| **MKV** | The very best streams YouTube offers, kept exactly as-is |
| **M4A** | Audio only, exactly as YouTube sends it |
| **MP3** | Audio only, converted to MP3 at the bitrate you pick (128-320 kbps; 192 recommended) |

Nothing is re-encoded except MP3: YouTube sends video and audio separately,
and ffmpeg just packs them into one file. YouTube has no MP3, so that one is
converted, which loses a little quality. YouTube's audio is only about
110-160 kbps to begin with; at 192 kbps the MP3 sounds like the original for
most listeners, and 320 kbps adds extra margin at about two-thirds more file
size. Pick M4A for the original.

**If downloads start failing,** YouTube probably changed something. Click
**Update yt-dlp** in the bar at the bottom of the window, and check the **Log**
for what yt-dlp said.

## What's inside

The installer carries three free, open-source tools in the app's own `tools`
folder. Video Vacuum uses only these copies:

| Tool | What it does | License | Official source |
|---|---|---|---|
| **yt-dlp** | Downloads the video from YouTube | Unlicense | [github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) |
| **Deno** | Runs YouTube's player code, which yt-dlp needs (yt-dlp's recommended runtime) | MIT | [github.com/denoland/deno](https://github.com/denoland/deno) |
| **FFmpeg** (with LAME) | Joins the video and audio into one file, and makes MP3s | LGPL | [ffmpeg.org](https://ffmpeg.org), [LAME](https://lame.sourceforge.io) |

- **yt-dlp and Deno** are the official release files, unchanged.
- **FFmpeg** is a small build made for this app: only the parts Video Vacuum
  uses, about 10 MB instead of several hundred. The
  [Build FFmpeg](.github/workflows/build-ffmpeg.yml) workflow builds it on
  GitHub Actions from FFmpeg's signed source code. Its source links and
  build settings are in `tools\licenses\SOURCES.txt` inside the app.
- **Every file is pinned.** Its exact version and SHA-256 checksum are listed
  in [`src-tauri/tools.json`](src-tauri/tools.json). Releases are built only
  from those files.
- **Update yt-dlp** (in the bottom bar) uses yt-dlp's own updater, because
  YouTube changes often.
- **If a tool ever goes missing** (antivirus sometimes removes files), a
  banner explains what each tool does and offers **Restore**. That downloads
  the exact pinned version from the tool's official release and checks its
  checksum. Reinstalling Video Vacuum works too.
- The tools' license texts are in the app's `tools\licenses` folder.

## Build it yourself

You need Node.js, Rust (MSVC toolchain) and the WebView2 runtime (built into
Windows 10/11). First fetch the bundled tools: the pinned versions are
downloaded and checksum-checked into `src-tauri/tools/`.

```powershell
npm install
powershell -ExecutionPolicy Bypass -File tools\fetch-tools.ps1
npm run tauri dev     # run in development
npm run tauri build   # make the installer in src-tauri/target/release/bundle/nsis/
```

See `docs/TECH_REFERENCE.md` for the details. Releases are built, tested and
published by the **Release** GitHub Actions workflow, which is started by hand. The original browser-based
version is kept at the git tag `v1.0.0-local-web`.

## Privacy

Video Vacuum collects nothing: no analytics, no tracking, no accounts, no
server of its own. It only talks to YouTube (through yt-dlp) when you look up
or download a video, and keeps your history on your own computer. Details,
including how to delete that history: [PRIVACY.md](PRIVACY.md).

## License

Copyright (C) 2026 TheMysticTurtle

Video Vacuum is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version. It comes with no warranty. See [LICENSE](LICENSE) for the full text.

Versions up to `v1.0.0-local-web` were released under the MIT License.

The tools Video Vacuum runs (yt-dlp, FFmpeg, Deno) are separate programs with
their own licenses. Video Vacuum doesn't include them.

## Credits

The video in the screenshots is **"Me at the zoo"** by **jawed** (Jawed Karim,
one of YouTube's co-founders). It was the first video ever uploaded to YouTube,
on April 23, 2005, and it appears here as a tribute to him as a pioneer and to
YouTube's beginnings. The video, its title and its thumbnail belong to their
creator. They're shown only to demonstrate the app, and Video Vacuum isn't
affiliated with or endorsed by him or YouTube.
