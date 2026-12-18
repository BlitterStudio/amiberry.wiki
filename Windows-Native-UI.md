# Windows 11 native UI (experimental)

Amiberry has an optional, experimental front end for Windows 11 built with WinUI 3, for x64 and ARM64. It replaces the built-in Dear ImGui GUI with a Library of machines and media and a machine editor, in the style of the Android and Apple apps. The emulation core is the same.

> [!IMPORTANT]
> The native UI is not part of the Amiberry releases. The installer and the portable ZIP on the [Releases](https://github.com/BlitterStudio/amiberry/releases) page, and the standard Windows build presets, use the Dear ImGui GUI. Native UI packages are unsigned test builds.

## Getting it

The [Windows native CI](https://github.com/BlitterStudio/amiberry/actions/workflows/windows-native.yml) workflow builds portable packages for each push to `master` and for pull requests. Open a successful run and download the artifact for your CPU:

| Artifact | CPU |
|---|---|
| `amiberry-windows-native-experimental-x64` | x64 (Intel and AMD) |
| `amiberry-windows-native-experimental-arm64` | ARM64 (Windows on Arm, Snapdragon X) |

GitHub keeps the artifacts for 7 days. Downloading them from the Actions page requires a GitHub account. [nightly.link](https://nightly.link/BlitterStudio/amiberry/workflows/windows-native.yml/master) offers the artifacts of the latest `master` run without one.

The artifact contains the portable ZIP, `amiberry-native-ui-experimental-<commit>-windows-<arch>-portable.zip`, and a screenshot from the automated UI test.

## Requirements

- Windows 11 (build 22000 or newer), x64 or ARM64.
- Nothing else to install: the package brings its own .NET 10 and Windows App SDK runtimes.

As in the regular ARM64 builds, the ARM64 package has no FFmpeg and no mpg123, because their vcpkg ports do not build for Windows on Arm. Compressed genlock video, MP3 decoding and the ZZ9000's FFmpeg-based media formats are therefore not available there.

## Running it

1. Extract the whole portable ZIP to a writable folder.
2. Run `Amiberry.exe`.

`Amiberry.exe` is the emulator. It starts the native UI, `native-ui/Amiberry.Windows.exe`, and talks to it over a private connection. Keep the `native-ui` folder next to `Amiberry.exe` and do not start `Amiberry.Windows.exe` on its own; without the emulator it only reports that it must be started through `Amiberry.exe`.

The package contains the `amiberry.portable` marker, so settings, configurations and other writable files stay inside the extracted folder. The native UI uses the same `.uae` configuration files and folder settings as the Dear ImGui build. See [Amiberry directories](https://github.com/BlitterStudio/amiberry/wiki/Amiberry-directories#if-you-want-to-keep-the-portable-mode-behavior) for portable mode.

## Using it

### Library

The Library opens first. Its pages are:

- **Machines**: your saved configurations. Play one, edit it, or create a new one with **New Machine**. With no saved machines yet, the page shows the model presets to start from.
- **Recent**: floppy disks, CDs and WHDLoad archives you played recently.
- **Floppy Disks**, **CDs** and **WHDLoad**: the files in the matching folders. Floppy disks and CDs can be played directly or in a saved machine with **Play in Machine…**.
- **Kickstart ROMs**: the ROMs Amiberry recognizes, with **Import ROMs…**, **Import Folder…**, **Add rom.key…** and **Rescan**. Import ROMs you own, or use the built-in AROS replacement.
- **App Settings**: the global settings, such as folders, default controllers, display and window defaults, and the default shortcuts.

**Play a File…** starts a floppy disk, CD or archive straight away. You can also drop a file on the window to play it.

### Machine editor

The editor groups the settings into **Overview**, **Hardware**, **Display & Sound**, **Input**, **Storage**, **Ports & Misc** and **All Settings**. The search box filters the current page as you type. Short help appears under a setting; longer help is behind the setting's help button. On a narrow window, a setting's control moves below its label.

- **Save** writes the configuration file. **Save As…** is in Save's drop-down menu and is always available, even without changes. The file picker opens in the current configuration's folder, or in the Configurations folder for a new machine.
- **Revert…** discards the changes made since the last save or apply.
- **Start Amiga** starts the machine. If it has unsaved changes, Amiberry asks whether to save them first or start without saving.

When a dialog rejects a value, it stays open with the error shown, so you can correct the input.

### During emulation

Starting or resuming emulation hides the main window. In the emulation window:

- Press **F12** to open the running machine's settings in the main window. **Resume Amiga** hides the main window again. F12 is the default **Open GUI** key; you can change it under **App Settings** → **Default Shortcuts**.
- The window menu (click the window icon or press Alt+Space) has **Machine settings**, **Pause / Resume**, **Amiga keyboard** and **Return to Library**. **Return to Library** stops emulation without asking.
- Closing the emulation window asks whether to stop emulation and return to the Library.

While the machine runs, the main window shows commands for it:

- **Current Machine** opens the running machine in the editor.
- **Drives & States** inserts and ejects floppy disks and CDs, and saves and loads states in slots or files.
- **Stop** stops emulation and returns to the Library.
- The **More emulation commands** menu has **Full Screen**, **Screenshot**, **Keyboard** (the on-screen Amiga keyboard), **Reset Amiga** and **Hard Reset**.

In the media pages, a running machine also gets **Insert into DF0:** and **Insert CD** in each file's menu.

The editor's main button names what it will do: **Resume Amiga**, or **Reset & Resume** or **Restart & Resume** when a changed setting needs a reset or a restart of the emulated machine. **Stop**, **Reset Amiga**, **Hard Reset** and applying a change that needs a reset or restart ask first, because they discard the work in the Amiga.

### Keyboard shortcuts

| Key | Where | Action |
|---|---|---|
| **F12** | Emulation window | Show the main window (default **Open GUI** key) |
| **Ctrl+F** | Main window | Focus the search box |
| **Ctrl+S** | Machine editor | Save the machine |

## Building it

The native UI is off by default. Turning it on with the CMake option `AMIBERRY_NATIVE_WINDOWS_UI=ON` removes the Dear ImGui GUI from that build. The option is Windows-only, supports x64 and ARM64, and cannot be combined with `USE_VULKAN=ON`.

You need the toolchain from [Compile from Source: Windows](https://github.com/BlitterStudio/amiberry/wiki/Compile-from-source#windows) (llvm-mingw, vcpkg, CMake and Ninja, with `LLVM_MINGW_ROOT` and `VCPKG_ROOT` set), plus the **.NET SDK 10 or newer** on `PATH`. CMake stops with an error if `dotnet` is missing or older.

```powershell
cmake --preset windows-native-release
cmake --build --preset windows-native-release
cmake --install out/build/windows-native-release --prefix out/install/windows-native-release
```

| Preset | Build |
|---|---|
| `windows-native-release` | x64 Release |
| `windows-native-debug` | x64 Debug |
| `windows-arm64-native-release` | ARM64 Release |
| `windows-arm64-native-debug` | ARM64 Debug |

Each preset inherits the matching standard Windows preset (for example `windows-release`) and adds `AMIBERRY_NATIVE_WINDOWS_UI=ON`. Because each preset has its own build directory under `out/build/`, the native and Dear ImGui builds do not share a CMake cache. If you configure by hand instead, use a separate build directory when you switch between the two.

The build publishes `windows/Amiberry.Windows/Amiberry.Windows.csproj` as a self-contained `win-x64` or `win-arm64` app, including the Windows App SDK, into the `native-ui` folder next to `Amiberry.exe`. NuGet downloads the Windows App SDK packages during the first build. `cmake --install` and packaging copy the whole `native-ui` folder. Run `out/build/<preset>/Amiberry.exe` or `out/install/<preset>/Amiberry.exe`.

A build or install directory has no `amiberry.portable` marker. Create an empty file with that name next to `Amiberry.exe` to keep its settings inside the folder; the CI packages add it the same way.

## Testing it

Two scripts check an installed build. Both run on copies in a temporary portable folder and do not touch your own configuration or media.

```powershell
./tests/windows_native_bridge.ps1 -AmiberryPath "$PWD/out/install/windows-native-release/Amiberry.exe"
./tests/windows_native_smoke.ps1 -AmiberryPath "$PWD/out/install/windows-native-release/Amiberry.exe"
```

- `windows_native_bridge.ps1` builds a test client in place of the UI (it needs `dotnet` on `PATH`) and checks the settings connection between the emulator and the UI. Part of the check downloads the WHDBoot tools from whdload.de, Aminet and GitHub. Set `AMIBERRY_NATIVE_TEST_SKIP_WHDBOOT_DOWNLOAD=1` to skip that part; the CI workflow does, because hosted runners cannot always reach those sites. `-RuntimeIdentifier win-x64` or `win-arm64` selects the client's architecture; the default matches the host.
- `windows_native_smoke.ps1` drives the real UI through UI Automation and needs an interactive Windows desktop. `-ScreenshotPath <file.png>` saves a screenshot of the result.

The Windows native CI workflow builds both architectures, runs both checks and uploads the packages. It runs alongside the standard Windows CI and does not replace the release builds.
