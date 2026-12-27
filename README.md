<div align="center">
  <a href="https://kaitangkevin.github.io/iLand/"><img src="dist/assets/iland-icon.png" width="100" height="100" alt="iLand app icon"></a>
  <h1>iLand</h1>
  <p><strong>Your MacBook notch, now a workspace.</strong></p>
  <p><a href="README.zh-CN.md">简体中文</a> · <a href="https://kaitangkevin.github.io/iLand/#tour">Watch the 20-second tour</a> · <a href="https://github.com/Kaitangkevin/iLand/issues">Feedback</a></p>
  <p>Music, calendar, focus and tasks.<br>One overview at the top of your Mac.</p>
  <p>Designed & created by <strong>PaJii</strong>.</p>
  <p><a href="https://kaitangkevin.github.io/iLand/">Explore the website</a> · <a href="https://kaitangkevin.github.io/iLand/download/">Download iLand</a> · <a href="https://kaitangkevin.github.io/iLand/about/">About</a></p>
</div>

[![Watch iLand in action on the website](dist/assets/iland-tour.jpg)](https://kaitangkevin.github.io/iLand/#tour)

**macOS 26.6+ · Apple silicon and Intel · 4.0 MB**

This build is ad hoc signed and unnotarized. [Read the first-launch guide](https://kaitangkevin.github.io/iLand/download/#install) before installing.

> **Now available · iLand 2.0** · Build 5<br>
> Orbi is now iLand. Open the new four-in-one Overview, swipe through dates, start a focus session and check off tasks without leaving your current app.<br>
> [Discover the release →](https://kaitangkevin.github.io/iLand/download/#whats-new) · [Get the latest version →](https://kaitangkevin.github.io/iLand/download/)

## Meet iLand

iLand, formerly Orbi, is a native macOS app that turns the space around your notch into a compact workspace. Hover near the top center of the screen to see what is playing, check your next event or pick up a task.

A floating navigation bar switches between tools. When a smaller panel opens under your pointer, it stays open long enough for you to move back in. You can adjust opening and closing speeds, pin the island or use Reduce Motion.

[Explore iLand on the official website →](https://kaitangkevin.github.io/iLand/)

[![iLand website: product overview and interactive workspace preview](docs/screenshots/website-overview.jpg)](https://kaitangkevin.github.io/iLand/)

*The official website, featuring an interactive preview with sample music, calendar events, and clipboard content. The preview does not access visitors’ personal data.*

## A workspace within reach

![iLand 2.0 Overview with sample music, calendar, focus timer and tasks](dist/assets/iland-overview.png)

### Music, without losing your place

See album artwork, title, artist and playback progress for supported tracks in Apple Music and Spotify. Pause, resume or skip from the expanded workspace.

QQ Music and NetEase Cloud Music use their installed app icons. Enable system audio access for a five-band waveform. The optional local tool for reading track details is separate from this DMG and is off by default.

Optional Safari and Chrome integration keeps the island visible when you pause a video. Each browser requires its own automation approval and JavaScript from Apple Events setting.

### Your day, at a glance

Swipe the five-day strip or click a date to center it and see its events. Close and reopen the island to return to today. Open the full month to look further ahead.

Calendar access is managed in settings. When access is unavailable, iLand provides guidance to help you enable the feature.

### Focus on the next task

Set a focus interval, pause it or take a timed break. The timer uses the clock to recover after sleep or a restart. Add, reorder and complete tasks directly in the island. Tasks stay on your Mac.

### Copied text, still close by

Search recent text clips, copy an item again or remove it. Choose a history limit or turn recording off in settings.

Clipboard history stays in running memory and clears when you quit iLand. It is designed for quick reuse during your current session.

### Battery information that fits

Connect your charger to see a dedicated power indicator and battery percentage. When the battery drops below **20%**, an amber reminder keeps the low charge visible.

Charging and music use the same compact width, with distinct content. Music takes priority when playing; the battery indicator can return afterward if it still needs to be shown. The macOS charging chime is filtered out of music detection.

Charging and low-battery reminders each have their own settings switch.

### A few more tools

Drop files into the tray, watch a chosen folder for download activity or open the mirror for a quick camera preview. The prompter supports timed scrolling and optional on-device voice following.

## Make iLand your own

The settings center brings search, category navigation, and feature controls together. A sidebar with colored icons, navigation controls, and clear sections makes preferences easy to find.

| Area | What you can manage |
|---|---|
| Workspace and appearance | Reorder modules, choose a landing page, adjust motion and set a preferred display. |
| Music | Manage music integration and related behavior. |
| Calendar | Configure calendar functionality and review access. |
| Clipboard | Manage clipboard functionality and clear history. |
| Battery and alerts | Choose whether charging and low-battery reminders appear. |
| Permissions | Review access states and find relevant system settings. |
| Software Update | Check for a newer version and choose automatic update preferences. |

iLand supports **English**, **Simplified Chinese**, and following the system language.

## Understand permissions

iLand puts access information in one place, with request, refresh, verification, or system-settings actions where appropriate.

| Feature | Access information |
|---|---|
| Apple Music and Spotify | Each player requires separate automation access for playback controls. |
| Safari and Chrome | Optional video detection uses browser automation. |
| Mirror | Camera access is requested when you start the preview. |
| Prompter | Voice following uses the microphone and on-device speech recognition. Timed scrolling needs neither. |
| System audio | Play audio and verify capture to enable live waveforms. Stop capture in Permissions. |
| Calendar events | Calendar access allows events to appear in the workspace. |
| Clipboard | Clipboard status and controls explain how copied text is used. |
| Start at login | Login startup status is available alongside the relevant controls. |

Some entries describe availability or verification rather than a separate macOS permission prompt. Review [the website’s permission guide](https://kaitangkevin.github.io/iLand/download/#permissions) for setup details.

## Updates inside the app

Use **Settings → Software Update** or the menu-bar update action to check for a newer release. Automatic checks and downloads are optional. Supported updates can be downloaded, installed, and followed by a relaunch from inside iLand.

Update archives are verified with Sparkle Ed25519 signatures. This update verification is separate from Apple Developer ID signing and notarization.

**Coming from Orbi?** Download 2.0 manually from the website. The app has been renamed, and the in-app update feed is separate from this website release. Quit Orbi before opening iLand. Both versions share an app identifier, so keep your old copy until you have confirmed your settings and reviewed permissions.

## Explore the website

The website is both a product introduction and a place to try iLand’s interaction before installing it.

| Page or experience | What you will find |
|---|---|
| [Overview](https://kaitangkevin.github.io/iLand/) | The product story, feature descriptions, and an interactive notch workspace. |
| Interactive workspace | Standby, music, charging, and low-battery previews; sample playback controls, track switching, and clipboard interactions. |
| Settings preview | Workspace, battery, permissions, and update sections. Module switches change the webpage demonstration. |
| [Download](https://kaitangkevin.github.io/iLand/download/) | The current installer, compatibility information, package details, and checksum. |
| [Installation](https://kaitangkevin.github.io/iLand/download/#install) | A step-by-step guide to installing and opening iLand. |
| [Permissions](https://kaitangkevin.github.io/iLand/download/#permissions) | An explanation of feature access and setup. |
| [Release notes](https://kaitangkevin.github.io/iLand/download/#whats-new) | Detailed information about the latest release. |
| [FAQ](https://kaitangkevin.github.io/iLand/download/#faq) | Answers about installation, playback detection, privacy, and updates. |
| [About](https://kaitangkevin.github.io/iLand/about/) | iLand and its creator, PaJii. |

The website supports English and Simplified Chinese, adapts to desktop and mobile screens, and includes DailyLaunch and MacNative listings. All interactive demonstrations use sample content and affect only the webpage.

<details>
<summary><strong>See the download page screenshot</strong></summary>

[![iLand website showing the 2.0 download and first-launch notice](docs/screenshots/website-download.jpg)](https://kaitangkevin.github.io/iLand/download/)

</details>

## Get started

**[Download iLand from the official website →](https://kaitangkevin.github.io/iLand/download/)**

| Requirement | Details |
|---|---|
| Operating system | macOS 26.6 or later |
| Mac architecture | Universal app for Apple silicon and Intel |
| Installer | iLand-2.0.dmg · 4.0 MB · [SHA-256](https://kaitangkevin.github.io/iLand/downloads/iLand-2.0.sha256) |
| App languages | English and Simplified Chinese, with a system-language option |

1. Download the DMG from the website. Compare its checksum with the published SHA-256 before opening.
2. Quit Orbi or iLand, open the disk image, drag **iLand** into **Applications** and eject the image.
3. Open iLand and review the feature and permission settings you want to use.

This website build uses an ad hoc signature. It has no Developer ID signature or Apple notarization, so macOS may block first launch. Only proceed if you trust the source. See the [installation guide](https://kaitangkevin.github.io/iLand/download/#install) and [Apple’s security guidance](https://support.apple.com/en-us/102445).

## Questions and feedback

Visit the [FAQ](https://kaitangkevin.github.io/iLand/download/#faq) for help with installation, permissions, music detection, clipboard behavior, and updates. [Report an issue](https://github.com/Kaitangkevin/iLand/issues/new/choose). When reporting an issue, include your macOS version and the steps that produced it. Avoid sharing private calendar entries, clipboard text, or other personal information.

## About this repository

This repository contains the public website, documentation, screenshots, downloadable app binaries, and update metadata. **The native iLand application source code is not public.**

Downloads and user-facing documentation link to the official website. The native app’s Swift files, Xcode project, signing keys, certificates, and development data are not included here.

## Created by PaJii

iLand is designed and created by **PaJii**, with a focus on making everyday tools feel close, clear, and natural on the Mac.

[Meet iLand and PaJii →](https://kaitangkevin.github.io/iLand/about/)

**© 2026 PaJii · iLand. All rights reserved.**

iLand is an independent application and is not affiliated with Apple. Apple, Mac, macOS, and Apple Music are trademarks used to describe platform compatibility and integration.
