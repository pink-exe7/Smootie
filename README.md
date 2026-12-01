# Smootie - Desktop Island 🌸

A beautiful desktop widget for Windows that shows the time, your calendar, your music and a notes pad with a timer, in a black or a pink theme.

## 📦 Download

1. Open the [Releases](https://github.com/pink-exe7/Smootie/releases) page.
2. Download the latest installer.
3. Run it.

## 🌍 Platform Support

- ✅ Windows 10 (build 19041+) / 11: full support, including screenshot exclusion
- 🟡 Linux (X11): works, tested on Kali; other distros not fully tested
- ⚠️ Linux (Wayland): limited; window management tools (`xdotool`, `wmctrl`) may not work

## 🚀 Features

- **Mode 1, Clock:** a minimal clock with the date.
- **Mode 2, Widget:** calendar, quote of the day, profile photo, and media controls (play/pause, next, previous) for YouTube.
- **Mode 3, Notes and Timer:** a notes pad with bold, italic, underline and a text color picker, quick shapes, and a glass-style timer with 1m and 5m presets.
- **Two themes:** black, and pink with its own glossy album art. Click the Smootie icon to switch.
- **Screenshot and recording:** capture the full screen at native resolution. On Windows the island stays on screen but is excluded from the capture.
- **Menu options:** start with Windows, hide from screenshots, and a quote editor.

## 🎮 Controls

- **Smootie icon:** switch theme between black and pink
- **Mode tabs:** switch between Clock, Widget and Notes
- **Camera button (Mode 2):** take a screenshot
- **Dots menu:** startup and privacy options

## 📸 Screenshot Feature

**Windows:** the island stays visible on screen but is excluded from the screenshot using `SetWindowDisplayAffinity` with `WDA_EXCLUDEFROMCAPTURE`.

**Linux:** the screenshot includes the island (no exclusion mechanism is available).

## 🐧 Linux Notes

Tested on Kali Linux (X11). The app needs `xdotool` and `wmctrl` for window management:

```
# Ubuntu/Debian/Kali
sudo apt install xdotool wmctrl

# Fedora/CentOS/RHEL
sudo dnf install xdotool wmctrl

# Arch Linux
sudo pacman -S xdotool wmctrl
```

If media controls don't work, also install `dbus-x11` and run `chmod +x Smootie`.

The app creates a `.desktop` file in `~/.config/autostart/` for automatic startup.

## 📱 System Requirements

- **Windows:** Windows 10 (build 19041+) / 11
- **Linux:** any modern distribution with X11
- **RAM:** 100 MB minimum
- **Storage:** 200 MB

## 🎨 Customization

- **Photos:** click the profile picture to choose a photo folder
- **Position:** the widget sits at the top-center of the screen automatically

## 🐛 Bug Reports

Send reports to [pink.exe7@gmail.com](mailto:pink.exe7@gmail.com). Please include:

- Operating system and version
- Desktop environment (for Linux)
- Error messages from the console

## 📄 License

Copyright © pink.exe (pink-exe7). All rights reserved.
Smootie is free to download and use for personal use. The source code is private and may not be copied, modified or redistributed.

Made by pink.exe 🌸 ([pink-exe7](https://github.com/pink-exe7)) 
