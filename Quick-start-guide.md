# Quick Start Guide

## Introduction
Amiberry comes in two flavors:
*   **Amiberry**: The standard version, fully featured, based on the latest WinUAE core. Recommended for most users (RPi 4/5, macOS, Desktop Linux).
*   **Amiberry-Lite**: Optimized for older/slower hardware (RPi 3 or older). Lacks some advanced features but is faster on limited devices.

## Requirements
*   **OS**: Linux (Debian 12/13, Ubuntu 22.04 LTS or newer, Fedora, AlmaLinux/Rocky Linux/RHEL 10, Arch), macOS, Windows 10/11, Android, iOS/iPadOS (TestFlight, see below), FreeBSD 14/15, or Haiku (R1/beta, x86_64). All builds are 64-bit; 32-bit hosts are not supported.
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

#### Fedora / AlmaLinux, Rocky Linux, CentOS Stream and RHEL 10
Recommended package repository setup:

```bash
curl -fsSL https://packages.amiberry.com/install.sh | sudo sh
sudo dnf install amiberry
```

Manual package install on Fedora:

```bash
sudo dnf install ./amiberry-*.rpm
```

On AlmaLinux, Rocky Linux, CentOS Stream or RHEL 10, enable EPEL first and install the `libserialport` RPM that comes in the same zip:

```bash
sudo dnf install epel-release
sudo dnf install ./amiberry-*.rpm ./libserialport-*.rpm
```
*(Download the latest `fedora` or `almalinux` zip for your CPU from [Releases](https://github.com/BlitterStudio/amiberry/releases). On RHEL, install EPEL from https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm.)*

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

#### Experimental native UI (Windows 11)
Unsigned test builds with a WinUI 3 interface for Windows 11 are available outside the releases. They have their own Library and machine editor, so the setup steps below do not apply to them. See [Windows 11 Native UI](https://github.com/BlitterStudio/amiberry/wiki/Windows-Native-UI).

### FreeBSD

```bash
pkg install amiberry
```

Each release also ships packages for FreeBSD 14 and 15 (amd64 and aarch64) on the [Releases](https://github.com/BlitterStudio/amiberry/releases) page, which can be newer than the ports tree. Download the one matching your FreeBSD version and CPU, then install it with `pkg install`, for example `pkg install ./amiberry-v8.6.0-freebsd15-amd64.pkg`. These packages are built against the `quarterly` package branch, which is the default on FreeBSD. If your system uses `latest`, use the ports package instead.

### Haiku

Each release ships a Haiku (R1/beta) package for 64-bit x86 on the [Releases](https://github.com/BlitterStudio/amiberry/releases) page. Download the `.hpkg` and install it with `pkgman`, which pulls the dependencies in from HaikuPorts, or double-click the downloaded file:

```bash
pkgman install ./amiberry-v8.6.0-haiku-x86_64.hpkg
```

### Android 🤖

Amiberry for Android is currently in **Closed Testing** on Google Play and is available only to [Ko-fi](https://ko-fi.com/midwan) members. Open Testing is planned after the next release, followed later by a public paid release.

The Android version has its own touch-friendly launcher. See [Android](Android) for availability, setup, touch controls and differences from the desktop builds. The steps below apply to the desktop builds.

### iPhone and iPad

Amiberry for iPhone and iPad is in testing on **TestFlight** and is available only to monthly [Ko-fi](https://ko-fi.com/midwan) members. It will be published on the App Store once it is ready. Like the Android version, it has its own native interface, so the steps below apply to the desktop builds.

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
