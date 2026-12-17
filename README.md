<p align="center">
  <img src="icon.png" width="128" height="128" alt="ClaudeNotchEV icon">
</p>

<h1 align="center">ClaudeNotchEV</h1>

<p align="center">A thin tab on the edge of your screen that shows what Claude is doing, and how much of your plan you've used.</p>

<h3 align="center">
  <a href="https://github.com/MilkshakeEV/ClaudeNotchEV/releases/latest/download/ClaudeNotchEV.dmg">⬇︎ Download for Mac</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/MilkshakeEV/ClaudeNotchEV/releases/latest/download/ClaudeNotchEV-Installer.exe">⬇︎ Download for Windows</a>
</h3>

<p align="center"><a href="https://github.com/MilkshakeEV/ClaudeNotchEV/releases/latest/download/ClaudeNotchEV.dmg">ClaudeNotchEV.dmg</a> · <a href="https://github.com/MilkshakeEV/ClaudeNotchEV/releases/latest/download/ClaudeNotchEV-Installer.exe">ClaudeNotchEV-Installer.exe</a> · always the newest version</p>

<p align="center">
  <img src="screenshot.png" width="294" alt="The ClaudeNotchEV panel: Claude Chat replying, two Claude Code sessions, and the plan's current session and weekly usage">
</p>

## Requirements

- **Mac:** any Mac, Apple silicon or Intel, with or without a notch, on macOS 14 Sonoma or newer
- **Windows:** Windows 10 or 11, 64-bit (Intel or AMD)
- For the Claude sources: the Claude desktop app and/or Claude Code (each is optional)

## Install on a Mac

1. Download **ClaudeNotchEV.dmg** with the button above and open it.
2. Drag **ClaudeNotchEV** onto the **Applications** folder.
3. Open it from Applications. It isn't notarized by Apple, so the first time macOS says it can't
   check it: click **Done**, then open **System Settings → Privacy & Security**, scroll to
   **Security** and click **Open Anyway** next to ClaudeNotchEV. You only do this once.

4. Open **Settings → Setup** and follow the checklist until every step has a green tick. It
   covers the Claude Code hooks, signing Claude Code in for plan usage, and Accessibility for
   exact Claude Chat.

More detail, including what to do if the Open Anyway button doesn't appear: [INSTALL.md](INSTALL.md).

## Install on Windows

The Windows version is new: it passes its automatic tests, but hasn't been tried on everyday PCs yet, so
you may find a rough edge.

1. Download **ClaudeNotchEV-Installer.exe** with the button above and open it.
2. It isn't signed, so Windows may say it protected your PC: click **More info**, then **Run anyway**.
3. Click **Yes** when Windows asks to allow changes, then **Next** and **Install**. The app goes into
   Program Files and the Start menu. You can delete the downloaded file afterwards.
4. Open **Settings → Setup** and follow the checklist.

More detail: [INSTALL.md](INSTALL.md#windows).

## What it shows

Move the pointer onto the tab and it grows into a small panel:

- **WORKING** (orange): Claude Chat (the desktop app's chat), Claude Code and Claude Browser,
  each on its own row: Asking for input, Running, Ready or Off. The tab glows yellow when Claude needs you.
- **CURRENT SESSION** (blue) and **WEEKLY** (green): your plan's usage, shared across Chat, Code
  and Browser, and optionally Claude Code's own token counts.

Anything that's a guess is tagged **Estimated**. Sources the app can't observe on your computer stay hidden.

## Updates

Open **Settings → About** and click **Check for Updates**. If there's a newer version, click
**Install and Relaunch**: the app downloads it from this page's releases, checks its checksum (and
on a Mac its signature), replaces itself and reopens. Everything is replaced, including the icon, and your
settings are kept. (If your version has no Install and Relaunch button yet, download the DMG once
and drag the app into Applications instead.)

On Windows, if an older version doesn't offer **Install and Relaunch**, download the installer above once. It
replaces the old copy and keeps your settings.

## Uninstall

Open **Settings → About** and click **Uninstall ClaudeNotchEV…** at the bottom. It removes the app, its
settings and its Claude Code hooks. On Windows you can also use **Settings → Apps**.

## Privacy

No accounts, no tracking. Nothing leaves your computer except **Check for Updates** (asks GitHub for
the latest release, and downloads it if you click Install, only when you click) and **plan usage**, if you turn it on (asks Claude's
usage service with your own Claude Code login). Your messages are never read.

Not affiliated with or endorsed by Anthropic.

[All releases](https://github.com/MilkshakeEV/ClaudeNotchEV/releases)
