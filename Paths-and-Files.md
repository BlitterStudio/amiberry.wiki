# Paths and Files Reference

This page summarizes where Amiberry stores data and how to override defaults. For the full startup rules, see [Amiberry Directories](Amiberry-directories).

## Environment overrides

Environment-variable support is platform-specific:

| Platform | Supported overrides |
|---|---|
| Linux, FreeBSD, Haiku | `AMIBERRY_DATA_DIR`, `AMIBERRY_HOME_DIR`, `AMIBERRY_CONFIG_DIR`, `AMIBERRY_PLUGINS_DIR` |
| macOS | `AMIBERRY_HOME_DIR`, `AMIBERRY_PLUGINS_DIR` |
| Windows | `AMIBERRY_HOME_DIR`, `AMIBERRY_PLUGINS_DIR` |

With the exception of `AMIBERRY_DATA_DIR`, non-empty overrides are treated as explicit targets and can be created later by Amiberry. `AMIBERRY_DATA_DIR` still needs to point to an existing bundled `data` directory.

## Common paths

The Linux column also applies to FreeBSD and Haiku.

| Purpose | Default (Linux) | Default (macOS) | Default (Windows) |
|---|---|---|---|
| HOME dir | `~/Amiberry` | `~/Documents/Amiberry` | `%USERPROFILE%\Amiberry` |
| Config file (`amiberry.conf`) | `~/.config/amiberry/amiberry.conf` | `~/Library/Application Support/Amiberry/amiberry.conf` | `%LOCALAPPDATA%\Amiberry\amiberry.conf` |
| Configurations | `~/Amiberry/Configurations` | `~/Documents/Amiberry/Configurations` | `%USERPROFILE%\Amiberry\Configurations` |
| Visual assets | `~/Amiberry/Visuals` | `~/Documents/Amiberry/Visuals` | `%USERPROFILE%\Amiberry\Visuals` |
| Kickstarts / ROMs | `~/Amiberry/ROMs` | `~/Documents/Amiberry/ROMs` | `%USERPROFILE%\Amiberry\ROMs` |
| Floppies | `~/Amiberry/Floppies` | `~/Documents/Amiberry/Floppies` | `%USERPROFILE%\Amiberry\Floppies` |
| Hard drives | `~/Amiberry/HardDrives` | `~/Documents/Amiberry/HardDrives` | `%USERPROFILE%\Amiberry\HardDrives` |
| CD-ROMs | `~/Amiberry/CDROMs` | `~/Documents/Amiberry/CDROMs` | `%USERPROFILE%\Amiberry\CDROMs` |
| WHDLoad archives | `~/Amiberry/LHA` | `~/Documents/Amiberry/LHA` | `%USERPROFILE%\Amiberry\LHA` |
| Save states | `~/Amiberry/SaveStates` | `~/Documents/Amiberry/SaveStates` | `%USERPROFILE%\Amiberry\SaveStates` |
| Screenshots | `~/Amiberry/Screenshots` | `~/Documents/Amiberry/Screenshots` | `%USERPROFILE%\Amiberry\Screenshots` |
| WHDLoad booter files | `~/.local/share/amiberry/WHDBoot` | `~/Documents/Amiberry/WHDBoot` | `%USERPROFILE%\Amiberry\WHDBoot` |
| Controller mappings | `~/.local/share/amiberry/Controllers` | `~/Documents/Amiberry/Controllers` | `%USERPROFILE%\Amiberry\Controllers` |
| Logfile | `~/Amiberry/Amiberry.log` | `~/Documents/Amiberry/Amiberry.log` | `%USERPROFILE%\Amiberry\Amiberry.log` |
| XDG data dir | `~/.local/share/amiberry` | n/a | n/a |

> Note: On macOS, first launch imports legacy `amiberry.conf` / `amiberry.ini` files from older locations into `~/Library/Application Support/Amiberry`, and also merges compatible legacy `Themes` / `Shaders` / `Bezels` folders into the new `~/Documents/Amiberry/Visuals` layout without deleting the old copies. A later launch can then offer to move the leftover legacy files and folders to Trash once the new layout is already in use.

## Windows portable ZIP

Official Windows portable ZIP releases include an `amiberry.portable` marker next to `Amiberry.exe`.

- The archive extracts into a single top-level portable folder
- Portable bootstrap settings live in `<portable-root>\Settings`
- Portable `.uae` configs live in `<portable-root>\Configurations`
- Managed writable directories such as `Controllers`, `WHDBoot`, `ROMs`, `Floppies`, and `SaveStates` stay next to `Amiberry.exe`
- Portable mode is resolved from the executable directory, not the current working directory
- Relative paths are enabled by default, so media inside the portable folder is saved as `./Floppies/game.adf` and the folder keeps working after it moves to another drive letter or mount point (see [Relative paths](GUI-Paths#relative-paths))

## Base content folder

The [Paths panel](GUI-Paths) includes an optional `Base content folder` setting.

- Amiberry stores this as `base_content_path` in `amiberry.conf`.
- When set, Amiberry derives the standard managed content/config directories from that root.
- Derived paths place visual assets in a separate `Visuals` / `visuals` subtree instead of under the machine-configuration directory.
- This is the easiest way to relocate the Amiberry content tree on macOS without launcher scripts or shell environment variables.
- Changes in the GUI are staged until you click `Apply`.
- If the selected root is missing managed folders, Amiberry shows a confirmation dialog listing them and lets you either create them or use the path as-is.
- Editing an individual path afterwards makes that entry an explicit override.
- Clearing `Base content folder` removes the bulk root and reverts only the still-derived entries to their normal defaults, while keeping any individual path overrides you already made.
- `base_content_path` does **not** move the bootstrap location of `amiberry.conf` or `amiberry.ini`.

## Case-sensitivity notes

- Linux filesystems are typically case-sensitive, so `roms` and `ROMs` are different folders. Amiberry uses the names shown above and renames a default folder that only exists under an older spelling, such as `roms`, on startup.
- macOS is often case-insensitive by default, but can be configured as case-sensitive. If you use a case-sensitive volume, match the exact folder names shown above.

## Additional paths managed by the GUI

These paths are stored in `amiberry.conf` and managed through the [Paths panel](GUI-Paths):

- `base_content_path`
- `config_path`
- `controllers_path`
- `retroarch_config`
- `whdboot_path`
- `whdload_arch_path`
- `floppy_path`
- `harddrive_path`
- `cdrom_path`
- `logfile_path`
- `rom_path`
- `rp9_path`
- `floppy_sounds_dir`
- `saveimage_dir`
- `savestate_dir`
- `screenshot_dir`
- `ripper_path`
- `inputrecordings_dir`
- `nvram_dir`
- `plugins_dir`
- `video_dir`
- `themes_path`
- `shaders_path`
- `bezels_path`

If you need to move or customize these, update them in the Paths panel and click **Rescan Paths** to create any missing folders and refresh the related resources.

The `plugins_dir` entry is also where optional shared-library plugins are discovered, including the QEMU-UAE PPC plugin (`qemu-uae.so`, `qemu-uae.dylib`, or `qemu-uae.dll`). See [QEMU-UAE PPC Plugin](QEMU-UAE-PPC-Plugin).
