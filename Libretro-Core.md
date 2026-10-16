# Libretro Core

Amiberry also builds as a libretro core for RetroArch-compatible frontends. This page covers core-specific loading behavior; controller hotkeys are documented separately in [RetroArch Commands](RetroArch-Commands).

## Content types

The core advertises these loadable extensions to the frontend:

`adf`, `adz`, `dms`, `fdi`, `raw`, `ipf`, `hdf`, `hdz`, `lha`, `lzh`, `zip`, `7z`, `uae`, `rp9`, `m3u`, `m3u8`, `iso`, `cue`, `ccd`, `nrg`, `mds`, `chd`

**Zip and 7z archives** holding floppy images appear in the frontend's Disc Control menu as one entry per image, sorted by name, so multi-disk games can be swapped without an `m3u` playlist. The first image is inserted at start. If you browse into the archive and pick a file, the core inserts that file and still lists the other images in the archive. An archive without floppy images is passed to the emulator unchanged.

**RP9 packages (`.rp9`)** can be loaded directly — the core parses the embedded manifest and applies hardware configuration automatically, just like the standalone GUI build. Use your frontend's content browser to select an `.rp9` file.

## WHDLoad

WHDLoad `.lha` content can be loaded directly by the core. The core uses the frontend save directory for writable data, and prepares the WHDLoad save folders there.

Make sure the required WHDLoad boot files are available in the frontend system directory or bundled with the core package. The core checks the frontend system and save directories when setting up the Amiberry runtime paths.

## Kickstart ROMs and `rom.key`

Put Kickstart ROMs where your frontend exposes them as the libretro system directory. The core also checks common `Kickstarts` and `whdboot/save-data/Kickstarts` subdirectories under the frontend system/save paths.

If your licensed ROM set uses Cloanto encryption, place `rom.key` alongside the ROMs. Current builds include `rom.key` in the libretro ROM scan so encrypted ROMs can be detected without a separate manual step.

## Paths

The core maps the frontend save directory to `AMIBERRY_HOME_DIR` so writable Amiberry files stay under the frontend-managed save area. If the frontend does not provide a save directory, the core falls back to the system directory when possible.

Standalone path overrides from `amiberry.conf` are ignored in libretro builds, because host paths must stay derived from the frontend-provided directories.

## Core options

### Statusline
The core supports RetroArch's statusline overlay — a text-based HUD that displays emulation state information (frame rate, CPU usage, etc.) overlaid on the emulated screen. Enable via your frontend's core options menu.

### Crop overscan
Controls whether the emulator crops the overscan border area of the native Amiga display output. Available as a libretro core option:
* **disabled** — show full display including overscan borders (default)
* **enabled** — crop overscan to show only the active content area

This is independent of the GUI's "Auto Crop" setting and applies specifically when running under RetroArch or compatible frontends.

## GDB remote debugging

The core includes the same GDB remote server as the desktop builds. Enable it with the `debugging_features` and `gdb_port` options in the loaded `.uae` file, then connect from the host with a GDB client. See [GDB Remote Debugging](GDB-Remote-Debugging).
