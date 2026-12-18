# Welcome to the Amiberry wiki!

<div align="center">
  <img src="https://i2.wp.com/blitterstudio.com/wp-content/uploads/2020/01/Logo-v3-1.png?resize=768%2C543&ssl=1" alt="Amiberry Logo" width="400"/>

  # Amiberry
  **Optimized Amiga Emulator for Linux, macOS, Windows, Android, iOS, FreeBSD and Haiku**

  [![Development Builds](https://img.shields.io/badge/Development%20Builds-nightly.link-orange)](https://nightly.link/BlitterStudio/amiberry/workflows/c-cpp.yml/master)
  [![Discord](https://img.shields.io/badge/Discord-Join%20Chat-5865F2?logo=discord&logoColor=white)](https://discord.gg/wWndKTGpGV)
  [![Mastodon](https://img.shields.io/badge/Mastodon-Follow-6364FF?logo=mastodon&logoColor=white)](https://mastodon.social/@midwan)
  [![Ko-Fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/X8X4FHDY4)
</div>

---

**Amiberry** is an optimized Amiga emulator for 64-bit ARM (AArch64), x86_64, RISC-V, and LoongArch64 hosts. It runs natively on **Linux**, **macOS**, **Windows**, **Android**, **iOS/iPadOS**, **FreeBSD** and **Haiku**, on hardware from low-power SBCs (like Raspberry Pi) to desktop workstations and mobile devices. 32-bit hosts are not supported.

## ✨ Features

-   **JIT compiler**: A Just-In-Time compiler for the 68k CPU on ARM64 and x86-64 hosts. The iPhone and iPad version has no JIT.
-   **WHDLoad BOOTER**: Native support for launching WHDLoad titles directly, handling all configuration automatically.
-   **RP9 Package Support**: Load self-contained `.rp9` packages that bundle game content with an XML manifest — Amiberry auto-configures hardware, ROMs, memory, and peripherals on load. See [RP9 Packages](RP9-Packages).
-   **ZZ9000 Emulation**: The MNT ZZ9000 expansion card with RTG (Zorro II with 4 MB VRAM, Zorro III with 128 MB VRAM + PIP/off-screen surfaces), Ethernet, ZZ9000AX audio, and the card's SDK services for MP3/FLAC/Vorbis audio, JPEG/PNG/WebP pictures and ZZPlay video. See [ZZ9000 RTG Card](ZZ9000-RTG-Card).
-   **RetroArch / Libretro Integration**: Controller mapping, hotkeys, WHDLoad loading, RP9 packages, and archive image support for compatible frontends.
-   **Host Tools Integration**: Launch host applications directly from the emulation.
-   **Dynamic File Handling**: Drag-and-drop support for floppies, hardfiles, archive images, config files, and RP9 packages.
-   **PowerPC Accelerator Support**: CyberStorm PPC and Blizzard PPC emulation, with optional QEMU-UAE plugin support on desktop platforms.
-   **Print-to-file Printer**: Capture parallel port output from Amiga applications to a host text file — useful for debugging and logging without physical hardware.
-   **Shader Parameter Persistence**: Adjusted CRT shader parameters are saved per-shader, per-display-type (native vs RTG) and persist across sessions automatically.
-   **Custom Bezel Overlays**: Use your own bezel PNG images (e.g., CRT monitor frames) with any shader. The emulator output is automatically fitted to the bezel's transparent screen area.
-   **Built-in GUI**: A Dear ImGui interface for mouse and controller navigation, with category-grouped configurations and checkbox-based ROM selection. The Android and iPhone/iPad versions have their own native interfaces, and Windows 11 has an optional, experimental [native UI](https://github.com/BlitterStudio/amiberry/wiki/Windows-Native-UI).
-   **KMSDRM / DRM-KMS Mode**: Direct display server access on Linux (no X11/Wayland) with improved stability and hardware VSync pacing — ideal for embedded/headless setups.
-   **Auto-Update**: Built-in update checker that detects new releases and downloads them directly — with SHA256 verification.

## 🚀 Getting Amiberry

### Linux 🐧

**Via package repository (recommended — automatic updates):**
```bash
curl -fsSL https://packages.amiberry.com/install.sh | sudo sh
sudo apt install amiberry      # Debian / Ubuntu / Raspberry Pi OS
sudo dnf install amiberry      # Fedora, AlmaLinux / Rocky Linux / RHEL 10
```

The repository at [packages.amiberry.com](https://packages.amiberry.com) supports Ubuntu 22.04 LTS (Jammy), 24.04 LTS (Noble), 25.10 (Questing), 26.04 LTS (Resolute), 26.10 (Stonking), Debian 12/13, Raspberry Pi OS, Fedora 45, and AlmaLinux, Rocky Linux, CentOS Stream and RHEL 10. The [Linux package guide](https://amiberry.com/linux-packages) lists the architectures for each release. Once set up, `apt upgrade` or `dnf update` will deliver future releases automatically.

**Via Ubuntu PPA:**
```bash
sudo add-apt-repository ppa:midwan-a/amiberry
sudo apt update && sudo apt install amiberry
```

**Via Fedora COPR:**
```bash
sudo dnf copr enable midwan/amiberry
sudo dnf install amiberry
```

**Via Flatpak (Flathub):**
```bash
flatpak install flathub com.blitterstudio.amiberry
```

**Via Arch Linux (AUR):**
```bash
yay -S amiberry
```

**Via AppImage (no installation):**
Download `Amiberry-<version>-x86_64.AppImage` (Intel/AMD) or `Amiberry-<version>-aarch64.AppImage` (64-bit ARM) from the **[Releases](https://github.com/BlitterStudio/amiberry/releases)** page, then:
```bash
chmod +x Amiberry-<version>-x86_64.AppImage
./Amiberry-<version>-x86_64.AppImage
```
The AppImage needs glibc 2.35 or newer (Ubuntu 22.04 or later). See the [AppImage guide](https://amiberry.com/linux-packages#appimage) for running without FUSE, portable `.home` folders and updates.

**Manual download:**
Download the latest `.deb` or `.rpm` from the **[Releases](https://github.com/BlitterStudio/amiberry/releases)** page or grab the latest **[Development Builds](https://nightly.link/BlitterStudio/amiberry/workflows/c-cpp.yml/master)**.

### macOS 🍎

Amiberry supports both Intel (x86_64) and Apple Silicon.

**Via Homebrew:**
```bash
brew install --cask amiberry
```

**Via DMG:**
1.  Download the latest `.dmg` from [Releases](https://github.com/BlitterStudio/amiberry/releases) or [Development Builds](https://nightly.link/BlitterStudio/amiberry/workflows/c-cpp.yml/master).
2.  Open the disk image.
3.  Drag `Amiberry.app` to your `Applications` folder.

> **Note**: For development builds, file associations for `.uae`, `.adf`, and `.lha` are set up automatically.

### Windows 🪟

Amiberry supports Windows x64 and Windows ARM64.

**Via installer:**
1.  Download the latest Windows installer from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Run the installer and launch Amiberry from the Start Menu.

**Via portable ZIP:**
1.  Download the latest Windows portable ZIP for your architecture from [Releases](https://github.com/BlitterStudio/amiberry/releases).
2.  Extract it to a writable folder.
3.  Launch `Amiberry.exe`.

Official portable ZIP releases include the `amiberry.portable` marker, so settings and managed content stay inside the extracted folder.

Both use the Dear ImGui GUI. An experimental WinUI 3 interface for Windows 11 is available as unsigned test builds outside the releases; see [Windows 11 Native UI](https://github.com/BlitterStudio/amiberry/wiki/Windows-Native-UI).

### Android 🤖

Amiberry supports Android 10+ on AArch64 and x86_64, with full ARM64 JIT support, a touch-friendly launcher, on-screen controls and gamepad support.

> [!NOTE]
> The Android version is currently in **Closed Testing** on Google Play, available only to [Ko-fi](https://ko-fi.com/midwan) members. Open Testing is planned after the next release, followed later by a public paid release on Google Play.

See [Android](Android) for details, and [Compile from Source](Compile-from-source#android) for build instructions.

### iPhone and iPad

Amiberry for iPhone and iPad uses the same emulation core as the other builds, with a native interface.

> [!NOTE]
> The iOS version is in testing on **TestFlight**, available only to monthly [Ko-fi](https://ko-fi.com/midwan) members. It will be published on the App Store once it is ready.

### FreeBSD

Install from the FreeBSD package repository:
```bash
pkg install amiberry
```

Each release also ships packages for FreeBSD 14 and 15 (amd64 and aarch64) on the **[Releases](https://github.com/BlitterStudio/amiberry/releases)** page, which can be newer than the ports tree. Download the one matching your FreeBSD version and CPU, then install it with `pkg install`, which fetches the dependencies from your configured repository:
```bash
pkg install ./amiberry-v8.6.0-freebsd15-amd64.pkg
```

These packages are built against the `quarterly` package branch, which is the default on FreeBSD. If your system uses `latest`, a dependency may have moved to a newer library version; use the ports package in that case.

### Haiku

Each release ships a Haiku (R1/beta) package for 64-bit x86 on the **[Releases](https://github.com/BlitterStudio/amiberry/releases)** page. Download the `.hpkg` and install it with `pkgman`, which pulls the dependencies in from HaikuPorts, or double-click the downloaded file:
```bash
pkgman install ./amiberry-v8.6.0-haiku-x86_64.hpkg
```

The package installs the binary into `/boot/system/bin`, its data into `/boot/system/data/amiberry` and a Deskbar entry under Applications. There is no Amiberry recipe in HaikuPorts, so the release package is the only supported way to install it. See [Compile from Source](Compile-from-source#haiku) to build it yourself.

## 📚 Documentation

Detailed guides and compatibility lists are available in the sidebar pages.

-   [[Quick Start Guide|Quick-start-guide]]
-   [[Compile from Source|Compile-from-source]]
-   [[WHDLoad Workflow|WHDLoad-Workflow]]
-   [[Input Mapping Guide|Input-Mapping-Guide]]
