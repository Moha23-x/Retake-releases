<p align="center">
  <img src="assets/logo.png" width="140" alt="Retake logo">
</p>

<h1 align="center">Retake</h1>

<p align="center">
  <b>Clip your best moments on Windows, the second they happen.</b><br>
  Instant replay, screen recording, screenshots, a clip library and a full editor, all in one light app.
</p>

<p align="center">
  <a href="https://github.com/Moha23-x/Retake-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Moha23-x/Retake-releases?label=download&style=for-the-badge&color=e84c4f" alt="Download"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f2329?style=for-the-badge&logo=windows" alt="Windows 10 and 11">
  <img src="https://img.shields.io/github/downloads/Moha23-x/Retake-releases/total?style=for-the-badge&color=1f2329" alt="Downloads">
</p>

---

## Download

1. Go to the **[latest release](https://github.com/Moha23-x/Retake-releases/releases/latest)**.
2. Download **Retake-Setup.exe** and run it.
3. Pick a folder (or keep the default) and click **Install**. Retake opens when it's done.

Windows may show "Windows protected your PC" the first time, because the app is new and not signed yet. Click **More info**, then **Run anyway**.

Retake updates itself. When a new version is out, it tells you, and you install it from **Settings → General → Updates** with one click.

## Features

### Capture
- **Instant replay**: Retake keeps the last few minutes in memory. Press the save hotkey and they become a clip.
- **Recording**: record as long as you want, with a small recording dot on screen.
- **Screenshots** with a hotkey.
- **Smart save**: say a word and Retake saves the clip, no key needed.
- **Your whole screen or one game window**, on any of your monitors.
- **Stretched resolutions** are recorded the way you see them (like 1280×960 on a 16:9 screen), with no black bars.
- **HDR** games are tone-mapped so clips don't look washed out.

### Quality
- Records on your graphics card: **NVIDIA NVENC, AMD AMF, Intel Quick Sync**, with a fallback for any PC.
- **H.264, HEVC and AV1**, at 30 to 144 fps, from 720p up to your screen's own resolution.
- **Automatic mode** picks the best settings for your PC.
- Light on your PC while you play: frames stay on the graphics card from capture to file.

### Sound
- Separate tracks for **game, Discord, other sounds and your microphone**, so you can change each one later.
- Mic mute hotkey and your own "clip saved" sound.

### Library
- All your clips and screenshots in one place, newest first, with **search**, filters by game, favorites and notes.
- **Player** in its own window, with full screen.
- Copy a clip for Discord, show it in its folder, rename or delete it.

### Editor
- **Trim and split**, change speed, and remove parts.
- **Text, drawing, shapes and arrows.**
- **Blur** faces, names or chat, and **zoom** into the action.
- **13 colour filters** (Vivid, Warm, Cool, Mono, Punch and more).
- **Captions** from your microphone, made on your PC.
- **Vertical video** for TikTok, Shorts and Reels.
- Save a copy at full size, 1080p or 720p, or as a **GIF**.

### Sharing
- **Export for sharing** at a size you choose (for example under Discord's limit).
- Upload to **Streamable** straight from Retake.

### More
- In-game **overlay** you can open over your game.
- Hotkeys for everything, a tray icon, and start with Windows.
- Dark design with an accent colour you can change.

## System requirements

- Windows 10 (version 2004 or newer) or Windows 11, 64-bit
- A graphics card from NVIDIA, AMD or Intel is recommended (Retake also works without one, more slowly)
- About 300 MB of disk space, plus space for your clips

## Privacy

Retake works offline. Your clips stay on your PC. Captions and Smart save run on your PC; nothing is sent anywhere. The only time Retake goes online is to check for updates here, and when you upload a clip to Streamable yourself.

## Credits

**Made by [Moha23-x](https://github.com/Moha23-x).**

Built with the help of **[Claude](https://claude.com/claude-code)**, Anthropic's AI, using Claude Code.

Retake is written in Rust and uses these open-source projects:

| Project | Used for | Licence |
|---|---|---|
| [FFmpeg](https://ffmpeg.org) | Video and sound encoding, editing, export | LGPL 2.1 |
| [egui / eframe](https://github.com/emilk/egui) | The app's windows and controls | MIT / Apache 2.0 |
| [windows-rs](https://github.com/microsoft/windows-rs) | Screen capture, sound, tray and hotkeys | MIT / Apache 2.0 |
| [Velopack](https://velopack.io) | Installer and automatic updates | MIT |
| [ONNX Runtime](https://onnxruntime.ai) | Runs the Smart save speech models | MIT |
| [openWakeWord](https://github.com/dscripka/openWakeWord) | Smart save speech models | Apache 2.0 |
| [Silero VAD](https://github.com/snakers4/silero-vad) | Detects when you speak | MIT |
| [image](https://github.com/image-rs/image), [tiny-skia](https://github.com/RazrFalcon/tiny-skia), [ab_glyph](https://github.com/alexheretic/ab-glyph) | Pictures, overlays and text | MIT / Apache 2.0 / BSD |

FFmpeg is used as separate DLLs under the LGPL; its source is at [ffmpeg.org](https://ffmpeg.org/download.html), and the build Retake ships comes from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds).

---

<p align="center">© 2026 Moha23-x. All rights reserved.</p>
