# Installing ClaudeNotchEV

ClaudeNotchEV puts a thin tab on the edge of your screen that shows what Claude Chat and Claude
Code are doing, and your Claude usage. It runs on any Mac (Apple silicon or Intel) with macOS 14
Sonoma or newer, with or without a notch, and on Windows 10 and 11: see [Windows](#windows) below.

## 1. Install
1. Open **ClaudeNotchEV.dmg** (from the Download button on the releases page).
2. Drag **ClaudeNotchEV** onto the **Applications** folder.
3. Eject the disk image.

## 2. Open it the first time
ClaudeNotchEV isn't from the App Store and isn't notarized by Apple, so macOS can't check it
automatically. Expect a warning the first time. On macOS 15 (Sequoia) and later, right-click → Open
no longer gets around it.

1. Open **Applications** and double-click **ClaudeNotchEV**.
2. macOS says it *cannot verify that ClaudeNotchEV is free of malware*. Click **Done** (not "Move to Trash").
3. Open **System Settings → Privacy & Security** and scroll down to **Security**.
4. Next to "ClaudeNotchEV was blocked to protect your Mac", click **Open Anyway**.
5. Click **Open Anyway** again and enter your Mac password.

On macOS 14, right-click the app → **Open** → **Open** also works. You only do this once.

**If the Open Anyway button doesn't appear**, or macOS says the app is "damaged", open
**Terminal** and run the following, then open ClaudeNotchEV again:

```bash
xattr -dr com.apple.quarantine /Applications/ClaudeNotchEV.app
```

This only removes the "downloaded from the internet" flag from ClaudeNotchEV.

## 3. First run
A welcome window explains what the app shows and offers three optional steps. Each one explains
itself before anything happens, can be skipped, and can be changed later in Settings:

| Step | What it does | Asks for |
|---|---|---|
| Claude Code | Installs small hooks in `~/.claude/settings.json` (backed up first) so the tab knows exactly when Claude Code is working or needs you | Nothing from macOS |
| Claude Chat | Watches the Claude desktop app's "Stop response" button to know when a chat reply is being written. Never reads your messages | Accessibility |
| Plan usage | Shows your plan's current session (5-hour) and weekly limits | Keychain access to your Claude Code login |

Launch at Login is a switch in the same window (macOS shows a "Background item added" notice).

After that, **move the pointer onto the tab** at the edge of your screen to see the details.

## 4. Make everything sync (Settings → Setup)
Open **Settings → Setup** for a checklist of six steps, each with a live ✓ when it's done and a
button that does it: keep the app in Applications, Launch at Login, install the Claude Code
hooks, sign Claude Code in, turn on plan usage, and allow Accessibility for exact Claude Chat.

- **Sign Claude Code in:** plan usage needs the login Claude Code saves on this Mac. In Terminal,
  type `claude` and press Return, then type `/login` exactly (with the slash) and press Return.
  Choose "Claude account with subscription", click **Authorize** in the browser, then type `/exit`.
- **Keychain prompts:** when macOS asks whether ClaudeNotchEV or `security` may use
  "Claude Code-credentials", type your Mac password and click **Always Allow**.
- **Sessions that were already open** when you installed the hooks: restart them once.

## Updating
Open **Settings → About** and click **Check for Updates**. If a newer version exists, click
**Install and Relaunch**: ClaudeNotchEV downloads it from GitHub, checks it, replaces itself and
reopens. Everything is replaced, including the icon; your settings and permissions are kept.
(If your version has no Install and Relaunch button yet, download the DMG from the release page
once and drag the app into Applications to replace the old one.)

## Removing it
Open **Settings → About** and click **Uninstall ClaudeNotchEV…** at the bottom. It takes the hooks out of
Claude Code's settings (a backup is saved first), removes the app's own settings, its Accessibility permission
and Launch at Login, moves the app to the Bin and quits. Claude, Claude Code and your login aren't touched.

# Windows
For 64-bit Windows 10 and 11 on Intel or AMD processors. Nothing else has to be installed first.

## Install
1. Open **ClaudeNotchEV-Installer.exe** (from the Download button).
2. The file isn't signed, so Windows may show *Windows protected your PC*. Click **More info**, then
   **Run anyway**.
3. Windows asks whether to allow changes: click **Yes**. It needs an administrator's OK because the app goes
   where programs normally go, `C:\Program Files\ClaudeNotchEV`.
4. Click **Next**, **Install**, then **Finish**. The app opens, and it's in the Start menu. You can delete the
   downloaded file.

If you already have the very first Windows version, the installer replaces it and keeps your settings.

## Set it up
**Settings → Setup** has the steps, each with a button and a tick when it's done: start with Windows, install the Claude Code hooks (your `settings.json` is backed up first), sign Claude Code in,
turn on plan usage, and detect Claude Chat replies.

- **Sign Claude Code in:** open a terminal, type `claude` and press Enter, then type `/login` exactly
  (with the slash) and press Enter. Choose "Claude account with subscription".
- **Sessions that were already open** when you installed the hooks: restart them once.
- Claude Code running inside **WSL** isn't seen.

Then **move the pointer onto the tab** at the edge of your screen to see the details.

## Updating
**Settings → About → Check for Updates**, then **Install and Relaunch** if there's a newer version. Windows
asks for your OK again.

## Removing it
Open **Settings → About** and click **Uninstall ClaudeNotchEV…** at the bottom, or use Windows' own
**Settings → Apps → Installed apps**. Both take the hooks out of Claude Code's settings and remove the app and
its settings.
