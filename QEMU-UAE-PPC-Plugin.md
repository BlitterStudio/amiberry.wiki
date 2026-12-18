# QEMU-UAE PPC Plugin

Amiberry can use an external `qemu-uae` plugin for PowerPC accelerator emulation. The plugin provides the QEMU-based PPC CPU implementation, while Amiberry keeps the emulator configuration, board selection, plugin loading, and packaging logic.

The plugin source code and prebuilt binaries live in the [amiberry-qemu-uae](https://github.com/BlitterStudio/amiberry-qemu-uae) repository. Prebuilt plugins for Linux (x86_64, aarch64), macOS (universal), and Windows (x64, arm64) are published on its [Releases page](https://github.com/BlitterStudio/amiberry-qemu-uae/releases).

The plugin is QEMU 11.1.4 with the UAE PPC patches. Amiberry's release packages bundle [v11.1.4-amiberry.2](https://github.com/BlitterStudio/amiberry-qemu-uae/releases/tag/v11.1.4-amiberry.2), which includes the WinUAE PPC optimizations and fixes a hang when the guest reboots while Amiberry is pausing it.

## Supported platforms

Dynamic QEMU-UAE PPC plugin loading is for desktop builds:

- Linux and FreeBSD: `qemu-uae.so`
- macOS: `qemu-uae.dylib`
- Windows: `qemu-uae.dll`

Android and iOS currently build with QEMU-UAE PPC plugin support disabled.

## Requirements

- Amiberry built with `USE_PPC=ON` and `USE_QEMU_PPC=ON`
- A compatible `qemu-uae` plugin in the configured plugins directory (download from [amiberry-qemu-uae releases](https://github.com/BlitterStudio/amiberry-qemu-uae/releases) or build it from [source](https://github.com/BlitterStudio/amiberry-qemu-uae))
- CyberStorm PPC or Blizzard PPC ROMs
- A PPC-capable AmigaOS setup

Amiberry currently requires qemu-uae API `3.8` or newer. The major API version must match exactly.

## Plugin placement

Put the plugin in Amiberry's normal plugins directory:

- Linux: the configured `plugins_dir`, `AMIBERRY_PLUGINS_DIR`, the installed libdir, `$HOME/Amiberry/plugins`, or the executable `plugins` directory depending on your layout. Official `.deb`/`.rpm` packages and AppImages already include the plugin
- macOS: `Amiberry.app/Contents/Resources/plugins/`. The DMG release already includes the plugin.
- Windows: the `plugins` folder next to `Amiberry.exe`. The release packages already include the plugin.

See [Amiberry Directories](Amiberry-directories) for the full plugin directory lookup rules.

## Building Amiberry with plugin support

Source builds do not download or build QEMU automatically. Download a prebuilt plugin from the [amiberry-qemu-uae releases](https://github.com/BlitterStudio/amiberry-qemu-uae/releases) or build it from the [amiberry-qemu-uae](https://github.com/BlitterStudio/amiberry-qemu-uae) repository, then place it in the plugins directory or pass it to CMake so it is bundled into the install/package layout:

```bash
cmake -B build -DUSE_PPC=ON -DUSE_QEMU_PPC=ON
cmake -B build -DUSE_PPC=ON -DUSE_QEMU_PPC=ON -DQEMU_UAE_PLUGIN=/path/to/qemu-uae.so
```

`QEMU_UAE_PLUGIN` must point to an existing plugin artifact, and CMake requires both `USE_PPC=ON` and `USE_QEMU_PPC=ON` when this option is used.

## Using it

1. Start Amiberry with `--log`.
2. Select a CyberStorm PPC or Blizzard PPC accelerator board.
3. Enable **PPC CPU emulation** in the [CPU panel](GUI-CPU).
4. Leave **PPC implementation** on **Automatic**, or select **QEMU** explicitly.
5. Boot the PPC-capable system.
6. Confirm the log reports the QEMU implementation instead of the dummy fallback.

If the plugin is missing, too old, or missing required symbols, Amiberry logs the plugin error and falls back to the dummy implementation, which runs no PPC code.
