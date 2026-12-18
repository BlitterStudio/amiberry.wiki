# Amiberry Directories

## Overview

Amiberry used to behave mostly like a portable app, expecting everything under the directory it was started from. Modern builds still support that mode, but the default directory layout now follows the host platform more closely.

This page documents the directory logic that is actually implemented in the codebase. "Linux" below also covers FreeBSD and Haiku, which use the same rules.

## Quick reference

Environment-variable support is platform-specific:

| Platform | Supported overrides |
|---|---|
| Linux, FreeBSD, Haiku | `AMIBERRY_DATA_DIR`, `AMIBERRY_HOME_DIR`, `AMIBERRY_CONFIG_DIR`, `AMIBERRY_PLUGINS_DIR` |
| macOS | `AMIBERRY_HOME_DIR`, `AMIBERRY_PLUGINS_DIR` |
| Windows | `AMIBERRY_HOME_DIR`, `AMIBERRY_PLUGINS_DIR` |

With the exception of `AMIBERRY_DATA_DIR`, these non-empty overrides are treated as explicit targets and created later if needed. `AMIBERRY_DATA_DIR` still needs to point to an existing bundled `data` directory. Portable mode ignores them.

Amiberry also supports an optional `base_content_path` entry inside `amiberry.conf`. That setting is loaded after `amiberry.conf` is found and lets the Paths panel derive the managed content/config directories from a single root without relying on environment variables.

## If you want to keep the portable mode behavior

If you prefer the older portable behavior, create an empty file named `amiberry.portable` next to the executable. When Amiberry sees that marker on startup, it switches to portable mode and resolves the bootstrap settings directory plus all managed writable paths relative to the executable directory, not the current working directory.

Official Windows portable ZIP releases already include this marker, so no manual setup is required after extracting them.
The executable directory must also be writable if you want to toggle portable mode from the GUI or keep portable settings and content there.

Portable mode also enables relative paths by default: configuration and `amiberry.conf` paths inside the portable folder are saved as `./...` paths, so the folder can move to another drive letter or mount point. Relative paths can be used outside portable mode too; see [Relative paths](GUI-Paths#relative-paths).

Portable mode works on Windows, Linux, FreeBSD and Haiku. macOS, iOS and Android ignore the marker and keep using their normal per-user locations.

### AppImage

An AppImage runs from a read-only mount, so it ignores `amiberry.portable` and the Paths panel disables the portable toggle. To keep settings and content beside the image instead, create a directory named after the full image filename plus `.home` before the first launch:

```bash
mkdir Amiberry-8.6.0-x86_64.AppImage.home
./Amiberry-8.6.0-x86_64.AppImage
```

The AppImage runtime then uses that directory as `HOME`, so Amiberry's normal Linux locations (`~/.config/amiberry`, `~/Amiberry`) end up inside it. Without a `.home` directory, the AppImage uses the same per-user locations as a native install.

## `amiberry.conf`

The bootstrap location of `amiberry.conf` and `amiberry.ini` depends on the platform:

- **Linux:** `$XDG_CONFIG_HOME/amiberry/amiberry.conf`, which defaults to `~/.config/amiberry/amiberry.conf`. In Flatpak builds this typically becomes `~/.var/app/com.blitterstudio.amiberry/config/amiberry/amiberry.conf`.
- **macOS:** `~/Library/Application Support/Amiberry/amiberry.conf`
- **Windows:** `%LOCALAPPDATA%\Amiberry\amiberry.conf`, or `%APPDATA%\Amiberry\amiberry.conf` when `LOCALAPPDATA` is not set
- **iOS:** the `Settings` folder inside the app's `Documents/Amiberry` folder
- **Android:** the app-private settings directory returned by `SDL_GetPrefPath("BlitterStudio", "Amiberry")`
- **Portable mode:** `<portable-root>/Settings/amiberry.conf`

If the file exists, Amiberry loads the paths stored inside it instead of using only the platform defaults.

The optional `base_content_path` entry inside `amiberry.conf` can then redirect the managed content/config directories from one root, but it does **not** relocate `amiberry.conf` or `amiberry.ini` themselves.

## Directory mapping

This is the startup logic Amiberry uses for its directory roots.

### DATA

The DATA directory is where the bundled `data` tree lives.

- **Linux:** `AMIBERRY_DATA_DIR` is honored if it points to an existing directory. Otherwise Amiberry uses the `share/amiberry/data` directory of the installation the running executable belongs to, so a custom install prefix or an AppImage uses its own files even when another copy is installed. It then falls back to the compiled install prefix (for example `/usr/share/amiberry/data`) and finally an executable-relative `data` directory for local builds or unpacked trees. Portable mode uses the `data` folder next to the executable.
- **macOS:** the DATA directory is inside the application bundle, at `Contents/Resources/data`.
- **Windows:** the `data` folder next to `Amiberry.exe`.

### HOME

The HOME directory is the root used for user content such as floppies, hard drives, ROMs, savestates, screenshots, and the logfile.

**macOS**
- If `AMIBERRY_HOME_DIR` is set and non-empty, that becomes HOME.
- Otherwise HOME defaults to `~/Documents/Amiberry`.

**Linux**
- In portable mode, HOME is the executable directory.
- If `AMIBERRY_HOME_DIR` is set and non-empty, that becomes HOME.
- Otherwise HOME defaults to `$HOME/Amiberry`.
- If that still cannot be resolved, Amiberry falls back to the executable directory.

**Windows**
- In portable mode, HOME is the executable directory.
- If `AMIBERRY_HOME_DIR` is set and non-empty, that becomes HOME.
- Otherwise HOME defaults to `%USERPROFILE%\Amiberry`.

### CONFIG

The CONFIG directory is where Amiberry stores `.uae` configuration files. It is named `Configurations` on every platform.

**macOS**
- `$AMIBERRY_HOME_DIR/Configurations` if `AMIBERRY_HOME_DIR` is set
- Otherwise `~/Documents/Amiberry/Configurations`

**Linux**
- Portable mode: `<portable-root>/Configurations`
- `AMIBERRY_CONFIG_DIR` if it is set
- Otherwise `$AMIBERRY_HOME_DIR/Configurations` if `AMIBERRY_HOME_DIR` is set
- Otherwise `$HOME/Amiberry/Configurations`
- Fallback: executable directory + `/Configurations`

**Windows**
- Portable mode: `<portable-root>\Configurations`
- `AMIBERRY_HOME_DIR\Configurations` if `AMIBERRY_HOME_DIR` is set
- Otherwise `%USERPROFILE%\Amiberry\Configurations`

Older versions kept configurations in a `conf` folder. Amiberry moves the files from a legacy `conf` folder into `Configurations` on startup.

### PLUGINS

The PLUGINS directory is where optional shared-library plugins such as capsimage, FloppyBridge, or the QEMU-UAE PPC plugin live. Amiberry loads the first matching plugin from these locations, in order:

1. `AMIBERRY_PLUGINS_DIR`, if it is set and non-empty.
2. The **Plugins override** from the Paths panel (`plugins_dir`).
3. The per-user plugins folder:
   - **Linux:** `$AMIBERRY_HOME_DIR/plugins`, or `~/Amiberry/plugins` when `AMIBERRY_HOME_DIR` is not set
   - **macOS:** `~/Library/Application Support/Amiberry/Plugins`
   - **Windows:** `%LOCALAPPDATA%\Amiberry\plugins`
4. The bundled or system plugins folder:
   - **Linux:** the `lib/amiberry` directory of the installation the running executable belongs to (including an AppImage's bundled plugins), then the compiled install libdir
   - **macOS:** `Contents/Resources/plugins` inside the application bundle
   - **Windows:** the `plugins` folder next to `Amiberry.exe`
5. **Linux and FreeBSD only:** the executable directory + `/plugins`.

Portable mode uses only the `plugins` folder next to the executable. The Mac App Store build, iOS and Android have no per-user plugins folder.

The QEMU-UAE PPC plugin is named `qemu-uae.so` on Linux/FreeBSD, `qemu-uae.dylib` on macOS, and `qemu-uae.dll` on Windows. See [QEMU-UAE PPC Plugin](QEMU-UAE-PPC-Plugin) for setup details.

## Base content folder (`base_content_path`)

The Paths panel can store an optional `base_content_path` inside `amiberry.conf`.

- This is intended for the "move my Amiberry content tree somewhere else" use case, especially on macOS where double-click app launches do not naturally inherit shell environment variables.
- When set, Amiberry derives the standard managed content/config directories from that root using the folder names below.
- The derived layout uses a separate visual-assets subtree, so `Themes`, `Shaders`, and `Bezels` no longer live inside the machine-configuration directory.
- In the GUI, the field is staged until you click `Apply`.
- If the chosen root is missing managed folders, Amiberry shows which ones are missing and lets you decide whether to create them before applying the change.
- Editing an individual path afterwards turns that entry into an explicit override.
- Clearing the setting removes the bulk root and restores only the entries that were still following it to the normal platform defaults, while preserving explicit per-path overrides.
- This does **not** move the bootstrap location of `amiberry.conf` or `amiberry.ini`; it only changes the managed directories recorded inside `amiberry.conf`.

### Folder names

All platforms use the same folder names, both under `base_content_path` and in the default layouts below:

- `Configurations`
- `Visuals/Themes`
- `Visuals/Shaders`
- `Visuals/Bezels`
- `Controllers`
- `WHDBoot`
- `LHA`
- `Floppies`
- `HardDrives`
- `CDROMs`
- `ROMs`
- `RP9`
- `SaveStates`
- `Screenshots`
- `Ripper`
- `InputRecordings`
- `NVRAM`
- `Videos`

The logfile is `Amiberry.log` in the same root. Save images for floppies are written to the root folder itself.

Older versions used other spellings on Linux, such as `roms`, `harddrives` or `whdboot`. When a default folder exists only under an older spelling that differs in letter case, Amiberry renames it to the current name on startup.

## Linux default split layout

When `base_content_path` is not set and portable mode is off, Linux keeps a split default layout:

### Directories in XDG data

These are created under `$XDG_DATA_HOME/amiberry` (or `~/.local/share/amiberry` if that variable is unset):

- `Controllers`
- `WHDBoot`
- `Ripper`
- `InputRecordings`
- `NVRAM`
- `Videos`
- floppy save images (in the `amiberry` folder itself)

### Directories in HOME

These are created under the configured HOME directory:

- `Configurations`
- `Visuals`
- `LHA`
- `Floppies`
- `HardDrives`
- `CDROMs`
- `ROMs`
- `RP9`
- `SaveStates`
- `Screenshots`
- `Amiberry.log`

## macOS and Windows default layout

On macOS and Windows, every managed folder from the list above is created under HOME (`~/Documents/Amiberry` on macOS, `%USERPROFILE%\Amiberry` on Windows, or `AMIBERRY_HOME_DIR`). Portable mode on Windows uses the same names next to `Amiberry.exe`.

On macOS the bootstrap settings files (`amiberry.conf` and `amiberry.ini`) are stored separately under `~/Library/Application Support/Amiberry`.

If Amiberry imports bootstrap settings or visual assets from an older layout, it keeps the old files in place for safety first. A later launch can then offer to move those leftover legacy files and folders to Trash after the new layout has already been used successfully.

## Android

On Android, environment-variable overrides and portable mode are not available.

- **HOME** and the managed content folders are in the app storage folder, `/storage/emulated/0/Android/data/com.blitterstudio.amiberry/files/`. The folders use the names listed above (`ROMs`, `Floppies`, `HardDrives`, `CDROMs`, `LHA`, `RP9`, `SaveStates`, `Screenshots`, `Visuals/...` and so on).
- **CONFIG** is the `Configurations` folder inside that app storage folder.
- **DATA**: the launcher unpacks the bundled data files on first start and after each update.
- **`amiberry.conf`** is kept in the app-private settings directory returned by `SDL_GetPrefPath("BlitterStudio", "Amiberry")`. This directory isn't visible to file managers.

See [Android](Android#storage-and-file-access) for the full folder table, file access permissions and importing files.
