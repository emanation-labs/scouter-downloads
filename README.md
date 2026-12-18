# Scouter

**Review Slippi replays, track your habits, and save your best plays on Windows.**

[Download the latest Windows x64 release](https://github.com/emanation-labs/scouter-downloads/releases/latest) · [Report a problem](https://github.com/emanation-labs/scouter-downloads/issues/new/choose) · [Privacy](PRIVACY.md) · [Credits](CREDITS.md)

## Get started

1. Open the latest release and download **Scouter-Setup-…-x64.exe** under Assets. The other files support automatic updates. GitHub’s source archives contain this documentation.
2. Run the installer. Some builds are unsigned and may trigger a Windows warning. Before running a file, check its origin and compare its SHA-256 with the digest on the GitHub release. Stop if they differ.
3. Connect your personal Slippi replay folder and enter your connect code. Choose how far back to look. You can browse other collections separately.
4. Open **Overview** to analyze your games. Short matches under 40 seconds are hidden by default.

## What you can do

| Section | Try this |
| --- | --- |
| Replays and Notes | Filter matches, review a stock and leave a note at a specific frame. |
| Overview and Dojo | Look for recurring decisions and compare them against actual replay moments. |
| Goals and Journal | Track a finding, create your own practice goal or reflect on a session. |
| Highlights | Save a clip or start with one of eight Auto Montage presets. Edit the selection before exporting. |

**Game footage** requires your own compatible Melee NTSC 1.02 ISO or GCM and Slippi Playback. Install [Slippi Launcher](https://slippi.gg/downloads) and check playback in Scouter’s settings. Scouter supports Playback 3.7.0 and 3.5.2. Regular Dolphin and Slippi Netplay cannot play embedded replays here. The game and emulator are distributed separately.

**MP4 export** uses [FFmpeg](https://ffmpeg.org/download.html) with H.264 (libx264) and AAC support. Starting with Scouter 0.19.0 on Windows x64, Scouter looks for a compatible copy. If needed, accept the verified download or choose your own executable. Manage the encoder, export folders and disk usage under **Highlights → Storage**. Browsing and analysis work without FFmpeg.

## Updates and support

Scouter checks this repository for public updates. Check the lower-left corner of the app for the installed version and update controls. You can also download the latest installer above.

Use [Issues](https://github.com/emanation-labs/scouter-downloads/issues/new/choose) for reproducible bugs and feature suggestions. Keep personal files and identifying details out of public reports. For security problems, use [private reporting](SECURITY.md).

This repository hosts Windows builds, documentation and support. Scouter’s application source is private. Third-party components retain their own licenses. Scouter is an independent project unaffiliated with Nintendo, HAL Laboratory or Project Slippi.
