# Quick Start Guide

## Introduction
Amiberry comes in two flavors:
*   **Amiberry**: The standard version, fully featured, based on the latest WinUAE core. Recommended for most users (RPi 4/5, macOS, Desktop Linux).
*   **Amiberry-Lite**: Optimized for older/slower hardware (RPi 3 or older). Lacks some advanced features but is faster on limited devices.

## Requirements
*   **OS**: Linux (Debian 12/13, Ubuntu 22.04 LTS or newer, Fedora, Arch), macOS, Windows 10/11, or Android.
*   **ROMs**: You need Amiga Kickstart ROM files (e.g., from Amiga Forever or Cloanto).

## Installation

### Linux 🐧

#### Debian / Ubuntu / Raspberry Pi OS
Recommended package repository setup:

```bash
curl -fsSL https://packages.amiberry.com/install.sh | sudo sh
sudo apt install amiberry
```

Manual package install:

```bash
sudo apt update
sudo apt install ./amiberry_*.deb
```
*(Download the latest .deb from [Releases](https://github.com/BlitterStudio/amiberry/releases))*

#### Fedora / RHEL
```bash
sudo dnf install ./amiberry-*.rpm
```
*(Download the latest .rpm from [Releases](https://github.com/BlitterStudio/amiberry/releases))*

#### Flatpak (Flathub)
```bash
flatpak install flathub com.blitterstudio.amiberry
```

#### AppImage (no installation)
Download the AppImage for your CPU (`x86_64` or `aarch64`) from [Releases](https://github.com/BlitterStudio/amiberry/releases), then:
```bash
chmod +x Amiberry-<version>-x86_64.AppImage
./Amiberry-<version>-x86_64.AppImage
```
*(Requires glibc 2.35 or newer. If FUSE is unavailable, add `--appimage-extract-and-run`. See the [AppImage guide](https://amiberry.com/linux-packages#appimage).)*

#### Arch Linux
```bash
yay -S amiberry
```

### macOS 🍎

#### Homebrew
```bash
brew install --cask amiberry
```

#### DMG Application
1.  Download the `.dmg` from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Open it and drag `Amiberry.app` to your `Applications` folder.

### Windows 🪟

#### Installer
1.  Download the latest Windows installer for your architecture from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Run the installer and launch Amiberry from the Start Menu.

#### Portable ZIP
1.  Download the latest Windows portable ZIP for your architecture from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Extract it to a writable folder.
3.  Run `Amiberry.exe`.

Official portable ZIP releases include the `amiberry.portable` marker, so settings and managed content stay inside the extracted folder.

### Android 🤖

Amiberry for Android is currently in **Closed Testing** on Google Play and is available only to [Ko-fi](https://ko-fi.com/midwan) members. Open Testing is planned after the next release, followed later by a public paid release.

The Android version has its own touch-friendly launcher. See [Android](Android) for availability, setup, touch controls and differences from the desktop builds. The steps below apply to the desktop builds.

## First Run & Setup

1.  **Launch**: Open Amiberry from your menu or Applications folder.
2.  **Kickstarts**: Copy your Kickstart ROMs to the `kickstarts` directory (see [[Amiberry directories|Amiberry-directories]]).
    *   Go to **Paths** -> **Rescan Paths**.
3.  **Quickstart**: Go to the **Quickstart** panel.
    *   Select a Model (e.g., A1200 or A500).
    *   On slower systems, set **Compatibility** to **Good compatibility (approximate)** if the default cycle-exact setting cannot keep full speed.
    *   Insert media: disk image (`.adf`, `.zip`, `.7z`), WHDLoad archive (`.lha` recommended), CD image, or an RP9 package (`.rp9`).
    *   **RP9 packages** — if you load a `.rp9` file, Amiberry reads the embedded manifest and automatically configures hardware model, ROMs, memory, expansion boards, and peripherals. No manual setup required. See [RP9 Packages](RP9-Packages) for details.
    *   Click **Start**.

For more details on directories, see [[Amiberry directories]].
