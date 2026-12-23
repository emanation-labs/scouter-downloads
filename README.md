<p align="center">
  <a href="https://scouter.win/"><img src="images/cover.png" alt="Scouter Beta — Slippi replay analysis for Super Smash Bros. Melee" width="100%"></a>
</p>
<p align="center">
  <strong><a href="https://github.com/emanation-labs/scouter-downloads/releases/latest">Download for Windows x64</a></strong>
  &nbsp; · &nbsp; <strong><a href="https://discord.gg/MvNUzzHwDF">Join the Discord</a></strong>
  &nbsp; · &nbsp; <a href="#what-you-need">Requirements</a>
  &nbsp; · &nbsp; <a href="#your-first-session">Setup</a>
  &nbsp; · &nbsp; <a href="#troubleshooting">Troubleshooting</a>
  &nbsp; · &nbsp; <a href="https://github.com/emanation-labs/scouter-downloads/issues/new/choose"><strong>Bugs &amp; feedback</strong></a>
</p>
<p align="center">
  <sub>The beta installer is unsigned, so Windows SmartScreen may show “Windows protected your PC” or “Unknown publisher”. <a href="https://scouter.win/#unsigned">What to expect</a></sub>
</p>

**Scouter is a free Windows companion for Melee players.** It’s a replay hub where you can search your Slippi matches by character, stage, or date and watch them right in the app. Find out when you keep getting grabbed out of shield, watch the exchanges behind the numbers, then track what changes over your next few sessions. When you land a zero-to-death, you can save that too.

**Your replays stay on your PC.** Dojo uses frame-by-frame analysis, statistics and machine learning to find patterns in your games. Scouter uses **no large language models (LLMs)** to analyze your play or write advice. [Privacy details](PRIVACY.md)

Once Scouter leaves beta, we’ll release **the full source code** under an open-source license.

## What’s new in [Scouter 0.22.3](https://github.com/emanation-labs/scouter-downloads/releases/tag/v0.22.3) — Tracking Your Progress

**Are you getting better at Melee?** Your win rate can stay flat while your opponents get stronger. Open **Overview → Progress** to see what’s changed.

### 📈 Progress

- Start with **Actual Results**. Use **Matchup Adjusted** to keep the matchup mix consistent or **Rated Rivals** to compare ranked games against similarly rated opponents.
- Pick any two weeks with the same character. Check opponent MMR, your ranked rating and past season finishes.
- See how often you won when you reached last stock first and when your opponent did.
- **Dojo → Over Time** points out when tougher opponents or different matchups may explain a change in results.

### 🎬 Play of the Session

- Watch your best play in Overview. Loop the clip or jump to a specific move.

### ⚡ Performance & Fixes

- Scouter finds matches faster. Retry an incomplete analysis without waiting for 20 new games.
- Improved goal tracking, playback, exports and safeguards for saved data.

**Existing users** — Run **Analyze** once after updating to set an accurate baseline for new custom goals. Your existing goals stay intact. [All releases](https://github.com/emanation-labs/scouter-downloads/releases)

## Thank you, [Fizzi](https://github.com/JLaferri) and the [Project Slippi](https://slippi.gg/) team

**Scouter wouldn’t exist without Slippi.** The replay format you created and [slippi-js](https://github.com/project-slippi/slippi-js) let us analyze matches frame by frame. With [Slippi Playback](https://github.com/project-slippi/Ishiiruka), players can jump from a Dojo finding straight to the exchange behind it.

Special thanks to the [Dolphin](https://github.com/dolphin-emu/dolphin) and [Ishiiruka](https://github.com/Tinob/Ishiiruka) developers for making Melee playback possible. [Full credits and licenses](CREDITS.md)

## Inside Scouter

<table>
  <tr>
    <td width="50%"><a href="images/overview.jpg"><img src="images/overview.jpg" alt="Sandbag projects a radar for Fox showing better defense and edgeguards over the last two weeks."></a><br><strong>Overview</strong><br>Compare your last two weeks with the two before them across six parts of your game, from neutral to recovery.</td>
    <td width="50%"><a href="images/dojo.jpg"><img src="images/dojo.jpg" alt="A Dojo finding about dropping shield against an attacking opponent"></a><br><strong>Dojo</strong><br>Compare similar decisions and jump to real examples, including times your choice worked.</td>
  </tr>
  <tr>
    <td width="50%"><a href="images/replays.jpg"><img src="images/replays.jpg" alt="Fox hitting Marth on Dream Land in Slippi Playback, with Scouter’s stock markers and a timestamped note"></a><br><strong>Replays &amp; Notes</strong><br>Find a matchup, step through the footage and leave a note on the exact frame.</td>
    <td width="50%"><a href="images/goals.jpg"><img src="images/goals.jpg" alt="Fox gets caught less often after teching toward center against Marth, down from 50% to 30% over 60 games."></a><br><strong>Goals &amp; Journal</strong><br>Track a Dojo finding or create a goal. Compare weekly results and 20-game checkpoints, then log a session reflection.</td>
  </tr>
  <tr>
    <td width="50%"><a href="https://scouter.win/#highlights"><img src="images/highlights.webp" alt="Sheik takes an Ice Climbers stock without taking damage on Yoshi’s Story"></a><br><strong>Highlights</strong><br>Sheik lands seven hits and finishes the stock offstage at 0%. <a href="https://scouter.win/#highlights">Watch at 60 fps</a> · <a href="images/highlights.jpg">Full-size screenshot</a></td>
    <td width="50%"><a href="images/presets.png"><img src="images/presets.png" alt="Auto Montage with eight presets and three target lengths"></a><br><strong>Auto Montage</strong><br>Pick a theme like Rivalry or Clutch Factor. Review the cuts and export game footage.</td>
  </tr>
</table>

<sub>Scouter uses demo profiles in these previews. Replays and Highlights show real Melee footage captured with Slippi Playback.</sub>

## Bugs & feedback

[Join the Scouter Discord](https://discord.gg/MvNUzzHwDF) to get help, compare Dojo findings or share clips. You can report a problem there without a GitHub account. To track a report here, choose a form below.

| What happened? | Start here |
| --- | --- |
| Scouter crashed, got stuck or lost your place | [Report a bug](https://github.com/emanation-labs/scouter-downloads/issues/new?template=bug.yml) |
| A replay won’t play or a montage won’t export | [Playback & MP4 help](https://github.com/emanation-labs/scouter-downloads/issues/new?template=playback.yml) |
| Dojo got a read wrong, a goal looks off or a highlight was missed | [Review a finding or clip](https://github.com/emanation-labs/scouter-downloads/issues/new?template=analysis.yml) |
| Something clicked, felt clunky or could be better | [Give feedback or suggest a feature](https://github.com/emanation-labs/scouter-downloads/issues/new?template=feature.yml) |

**GitHub issues and public Discord channels are visible to others.** Remove player names, connect codes and personal file paths from text and screenshots. Keep raw logs, replays and game images off the thread. [Report a security issue privately](SECURITY.md).

<details>
<summary><strong>What makes a useful report?</strong></summary>

[Search existing reports](https://github.com/emanation-labs/scouter-downloads/issues) first. If someone has the same problem, add a detail that might explain when it happens. A short example is plenty.

> Scouter 0.19.1 on Windows 11. In Dojo I opened “Tech toward center” and clicked Watch. In the Fox vs. Marth example at 0:41 on Battlefield, Fox rolled toward the edge. I expected this example under “Away from center”. The other two examples looked right.

Look in Scouter’s bottom-left corner for the version. For a crash, tell us the last thing you clicked and whether it happens every time. If you’re sharing feedback elsewhere, you can use the same format.

</details>

## What you need

**Start with your `.slp` files.** You can browse replays, review position and input data, and analyze matches without installing a video encoder or configuring an emulator.

| I want to… | What to set up |
| --- | --- |
| Browse replays and leave timestamped notes | Choose a replay folder. Add other players’ collections separately to keep them out of your training history. |
| Get personal analysis, track goals or find highlights | Connect your personal folder and enter your Slippi connect code. Run **Overview → Analyze** for training and **Highlights → Analyze** for clips. These scans are independent. |
| Watch match footage, Dojo moments or highlight clips | Install [Slippi Launcher](https://slippi.gg/downloads) and its **Playback** build. Supply your own Melee **NTSC 1.02** game image (`.iso` or `.gcm`). Check **Settings → Playback**. |
| Use the 3D guides in Dojo | Set the game image in Playback settings. Scouter reads the models locally for supported examples. |
| Export an MP4 or render a montage | Set up game footage first. Scouter checks for **FFmpeg** on your first export. Choose **Install automatically** if prompted, or [use your own copy](#video-export). |

### System requirements

- **Windows x64** on an Intel or AMD PC. We recommend an up-to-date Windows 11 installation. The app window needs at least **1024 × 700** of usable space after display scaling.
- **Playback** runs Slippi on your PC. Playing a replay smoothly in Slippi Launcher is a useful check before setting up footage in Scouter.
- **Storage** varies with your replay library and saved videos. Leave several GB free for video work. Temporary frames can take much more space than the final MP4.
- **Internet** is used for Slippi rating lookups, update checks and optional downloads. Replay analysis runs locally. [Privacy and local files](PRIVACY.md)

## Your first session

1. **Install Scouter.** Download the **`-x64.exe`** installer from [our latest GitHub release](https://github.com/emanation-labs/scouter-downloads/releases/latest). If [Windows SmartScreen](https://scouter.win/#unsigned) appears, check that you downloaded the installer from this repository. Select **More info → Run anyway** if you trust the file and Windows offers that option.
2. **Pick your games.** Choose your main Slippi folder, a history range and your connect code. If you use multiple accounts, switch profiles or combine them. Matches under 40 seconds are hidden by default.
3. **Find a pattern.** Run **Analyze** in Overview. Open a finding in **Dojo** and check the examples. Try a different response, track it in **Goals**, and write down what you tried in **Journal**.

## Video export

Scouter checks for a working encoder before exporting. If you want to prepare it ahead of time, open **Highlights → Storage** or **Settings → Storage**.

- **Set up** offers a verified download of FFmpeg 9.1 Essentials from Gyan Doshi on GitHub (about 114 MB). Scouter asks before downloading. [License and source information](CREDITS.md)
- **Locate** lets you choose a trusted `ffmpeg.exe` with H.264 (`libx264`) and AAC support. Scouter tests both before using it.
- **Storage** shows disk usage and export folders. **Montages** lets you browse, rename or delete finished videos. Adding an existing MP4 links the original file. Check its path before deleting it.

## Troubleshooting

<details>
<summary><strong>Why does a replay show dots instead of game footage?</strong></summary>

Data view shows the recorded positions and inputs. For footage, check **Settings → Playback**. Use official **Slippi Playback 3.7.0 or 3.5.2**. Regular Dolphin and Slippi Netplay are incompatible with embedded playback. Confirm the game image and select **Game footage** in Replays. Real matches open paused when configured. Scouter remembers an explicit switch to Data view.

</details>

<details>
<summary><strong>Why does Dolphin flash briefly or take a moment to seek?</strong></summary>

On some Windows systems the Slippi window appears briefly while Scouter attaches it to the player. A long jump can take a few seconds while Dolphin reconstructs the match. If playback never appears, try the same replay in Slippi Launcher and verify the paths in Playback settings.

</details>

<details>
<summary><strong>Where are my matches or my next report?</strong></summary>

Check the selected folder, profile, history range and replay filters. Expand the matches-ready count for indexing details. Training focuses on the last 14 days and can use up to three months for trends. After the first report, a normal refresh becomes available after 20 new eligible games. Highlights has its own scan.

</details>

<details>
<summary><strong>Why is Questions disabled?</strong></summary>

Question answering is unavailable in this beta. You can read previously saved questions and add timestamped notes.

</details>

## Updates and support

Check the lower-left corner of Scouter for updates or get the [latest installer](https://github.com/emanation-labs/scouter-downloads/releases/latest). For help, [choose a report form](#bugs--feedback).

[Report a problem](https://github.com/emanation-labs/scouter-downloads/issues/new/choose) · [Report a security issue privately](SECURITY.md) · [Privacy](PRIVACY.md) · [Credits](CREDITS.md) · [scouter.win](https://scouter.win/)

This repository hosts downloads, documentation and support. Scouter’s source code is private during beta. The game and emulator are distributed separately. Scouter is an independent project unaffiliated with Nintendo, HAL Laboratory or Project Slippi.
