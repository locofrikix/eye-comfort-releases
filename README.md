# Eye Comfort

A small Windows app that makes screens easier on your eyes: warm tint, dimming, and break reminders. No installer, no account, one `.exe`.

**Requires:** Windows 10 or 11.

## Install

Download `EyeComfort.exe` from [Releases](../../releases/latest) and run it. It lives in the system tray. Put it in a folder you can write to (not `Program Files`) so it can update itself.

Windows SmartScreen may warn on first run: click **More info → Run anyway**.

## Features

### Screen
- **Color temperature and brightness** for the whole screen.
- **Presets:** Add, edit and delete your own, each with an optional shortcut.
- **Invert:** turns white documents dark, with your own background and text colors.
- **Pointer tint:** the mouse pointer follows the tint.
- **Adaptive tint:** shifts the temperature automatically, warmer on white pages, cooler on dark content.
  - Set the warmest and coolest limits (hold a slider to preview).
  - Speed: slow, medium or fast.
  - Privacy: the screen is shrunk to a tiny image in memory only. Nothing is saved or sent anywhere.

### Apps
- **Per-app settings** for a program, or only when its window title contains some text.
- Each can use its own temperature and brightness, copy a preset, turn the filter off, invert, or pause reminders.

### Reminders
- **Blink:** a silent, gentle reminder to blink.
- **20-20-20:** every 20 minutes, look 20 feet away for 20 seconds.
- **Take a break:** a longer break with a full-screen break window.
- **Custom reminders:** your own name, interval, message, icon (or your own picture) and sound.
- **Options per reminder:** pre-start countdown, postpone (with a limit), sound on/off, and a **Preview** button.
- **Pop-up size** slider with a live preview.
- **Pause media** during breaks, with a list of excluded apps.
- Reminders pause when you're away from the computer.

### Shortcuts
- Global shortcuts for filter on/off, reminders on/off and take a break now.
- Any preset can have its own shortcut.
- The Windows key is supported (Windows reserves some combinations, such as Win+D).

### General
- Light, dark or system theme, with accent colors, a custom color, or your Windows accent.
- Start with Windows.
- Automatic update check and one-click update, with release notes under **What's new**.

## Settings

Saved at `%AppData%\EyeComfort\settings.json`. Delete that file to reset everything.

## Updates

The app checks this repository's latest release and replaces itself after you confirm. You can skip a version or turn the check off.
