# Release Test Script

Before you start testing, make sure that *all* automated builds are green: the C/C++ CI workflow, the FreeBSD and Haiku workflows (they run for release tags), and the Apple native and Windows native workflows.

Prerequisites: a machine to test on, Kickstarts (1.2 until 3.2.2) for A500, A1200, A3000, A4000 and A4000T, Workbench 3.1, 3.1.4 or 3.2, and some Amiga and Amiberry knowledge.

## Release downloads to check

Download each package from the release (or the tag's CI artifacts) and start it once. Every package must start and reach the GUI.

| Platform | Packages | Front end |
|---|---|---|
| Linux x86_64 and aarch64 | Debian (bookworm, trixie) and Ubuntu (22.04 amd64; 24.04 amd64; 25.10 and 26.04 amd64 and arm64) `.deb` files, Fedora and AlmaLinux/EL10 RPMs, AppImage, Flatpak (Flathub), PPA | Dear ImGui |
| macOS | Universal DMG (Apple silicon and Intel) | Dear ImGui |
| Windows x64 and ARM64 | Signed installer and portable ZIP | Dear ImGui |
| FreeBSD 14 and 15, amd64 and aarch64 | Release packages | Dear ImGui |
| Haiku x86_64 | Release package | Dear ImGui |
| libretro | Linux, Windows and macOS cores plus `amiberry_libretro.info` | RetroArch |

Builds that are not release assets get their own checks below: the macOS and iOS apps (App Store Connect and TestFlight), Android (Google Play closed testing), and the experimental Windows native UI (unsigned artifacts of the Windows native CI workflow).

There are no 32-bit packages: Amiberry 8.6.0 and later run only on 64-bit hosts.

## Desktop GUI tests

Build Amiberry in a *clean* environment as described in [Compile from Source](https://github.com/BlitterStudio/amiberry/wiki/Compile-from-source).

On Linux, do the following in KMS, Wayland and Xorg. Repeat on macOS, Windows x64, Windows ARM64, FreeBSD and Haiku. None of the steps should fail.

1. Start Amiberry. The configuration GUI should appear.
2. Press **Reload**. Amiberry should reload the current configuration from disk and show the GUI again.
3. Configure the path to the Kickstarts, and use Quickstart to configure an A500. Start emulation and wait a few seconds until the Kickstart screen appears. Go back to the GUI and resume emulation. Go back to the GUI again and turn on **Native on-screen display** in the Miscellaneous panel. Go back to emulation and ensure you get at least 50 fps. Go back to the GUI once more and check that the **Reload** button now reads **Stop**. Press it and ensure emulation stops and the GUI stays open.
4. Exit Amiberry, start it again (not restart) and load the configuration. Ensure that the correct machine and configuration were loaded.
5. Do steps 3 and 4 with an A1200, A3000, A4000 and A4000T. Ensure that the correct ROM is selected on the ROM page.

Configurations:

- Use Quickstart to configure a machine, and save the configuration with a unique name. Delete it.
- Use Quickstart to configure a machine, save it with the default name (default), and delete it.
- Use Quickstart to configure a machine, and save the configuration with a unique name. Change the Description, and save.

Floppies, memory and CD:

- Boot with an ADF (game or Workbench disk, it doesn't matter).
- Change the floppy drive speed and repeat the above.
- Check that Z2 and Z3 memory work by booting first with only Z2 memory, then with Z2 and Z3, and then with only Z3.
- Boot the AmigaOS 3.2 ISO. Hold both mouse buttons when you start emulation and choose CD0 as the boot device.

Hard drives:

- Install Workbench to a directory (**Hard drives/CD**, **Add directory**) and make sure it boots and works.
- Create a HDF file (`truncate -s 1G System.hdf`). Add it with UAE as controller and make sure you can format it when you start from the Install ADF (RDB emulation). Install Workbench to it and make sure it boots and works properly.
- Create a HDF file (`truncate -s 1G System.hdf`). Add it with the A600/A1200/A4000 IDE as controller and make sure you can partition and format it when you start from the Install Workbench disk. Install Workbench to it and make sure it boots and works properly.
- Boot to Workbench and use the three-finger salute (Ctrl + both Amiga keys) to reboot the emulated Amiga. Ensure that the keyboard works after Workbench has loaded again.

RTG:

- Add a UAE Zorro III card and install P96. Make sure RTG works.
- Select a ZZ9000 [Zorro III] board with the ZZ9000 drivers installed and make sure RTG works. See [ZZ9000 RTG Card](ZZ9000-RTG-Card).

## Features to check

- **WHDLoad:** in the Paths panel, press **Update WHDBooter files** and check that WHDLoad and the Kickstart RTB files download. Then start a WHDLoad `.lha` game from Quickstart and from the command line (`amiberry game.lha`). See [WHDLoad Auto-booting](WHDLoad-Auto-booting).
- **PowerPC:** with a CyberStorm PPC or Blizzard PPC board and **PPC implementation** set to **Automatic**, start with `--log` and check that the log reports the QEMU implementation from the bundled `qemu-uae` plugin, not the dummy fallback. See [QEMU-UAE PPC Plugin](QEMU-UAE-PPC-Plugin).
- **IPC:** with emulation running, `python tools/ipc_client.py PING` answers `PONG`, and `GET_STATUS` and `PAUSE`/`RESUME` work. On Windows this uses the named pipe. See [IPC Socket Support](IPC-Socket-support).
- **GDB server:** tick **GDB server** in the Miscellaneous panel, check that the panel shows **Listening on 127.0.0.1:2345**, and connect with an m68k GDB (`target remote 127.0.0.1:2345`). `GDB_SERVER_STATUS` over IPC reports the same state. See [GDB Remote Debugging](GDB-Remote-Debugging).
- **Multi-threaded CPU:** on a 68020 or later machine at the fastest CPU speed, check that the CPU runs on its own thread (see [CPU](GUI-CPU#multi-threaded-cpu)) and that pausing, save states and resets work.

## Native front ends

These builds have no Dear ImGui GUI. For each, start a machine from a model, insert and eject a floppy, save and load a state, and quit back to the launcher.

- **macOS and iOS (SwiftUI apps):** the App Store Connect / TestFlight builds. Check the Library, the machine editor and importing Kickstart ROMs.
- **Android:** the Google Play closed-testing build on a phone and on Android TV. Check the Library, **Machine setup** for a new machine, **Copy to Amiberry library**, attaching a file from shared storage without copying it, and the in-game menu. See [Android](Android).
- **Windows native UI (experimental):** the unsigned x64 and ARM64 packages from the Windows native CI workflow on Windows 11. These are not release assets, and the signed release downloads keep the Dear ImGui GUI.

## libretro core

Load the core in RetroArch and check:

- A floppy game, a CD32 game with **CD32 Pad** selected under **Quick Menu → Controls**, a WHDLoad `.lha`, and a `.uae` configuration loaded as content.
- With **Internal VSync** set to **Standard** on a 50 Hz display, a PAL game runs at full speed.
- An RTG screen shows correct colours.

See [Libretro Core](Libretro-Core).

## Vulkan renderer (experimental)

When testing a build with the Vulkan renderer enabled (`-DUSE_VULKAN=ON -DUSE_OPENGL=OFF`), perform these additional smoke checks:

### Build Verification
1. Confirm the build completes without errors (Vulkan requires MoltenVK/Vulkan SDK headers).
2. Verify the binary contains Vulkan-specific log strings using `strings Amiberry | grep -i "VulkanRenderer"`.

### Startup and Initialization
1. Start Amiberry with `--log` flag to capture initialization messages.
2. Check for these deterministic Vulkan initialization logs:
   - `VulkanRenderer: initialization complete (swapchain NxM, N images)`
   - `VulkanRenderer: found suitable GPU:` or `VulkanRenderer: selected GPU:`
   - `VulkanRenderer: VMA allocator created`
   - `VulkanRenderer: logical device created`
3. Confirm no Vulkan validation-layer errors in the log.

### First Frame and Present
1. Start emulation (any quickstart model is sufficient for a few seconds).
2. Check for these deterministic first-frame logs (may appear during or after first frame submission):
   - `VulkanRenderer: first upload complete`
   - `VulkanRenderer: first submit complete`
   - `VulkanRenderer: first present complete`

### Resize and Swapchain Recreation
1. While emulation is running, resize the window.
2. Check for these deterministic resize/recreate logs:
   - `VulkanRenderer: swapchain recreated (NxM, N images)` (if swapchain was recreated)
   - `VulkanRenderer: resize skipped due to zero extent (0x0)` (if window was minimized)
3. Confirm emulation continues smoothly after resize.

### Fallback Renderer Regression Check
1. Rebuild with `USE_VULKAN=OFF` and `USE_OPENGL=ON` (the default).
2. Verify the build completes and the binary contains OpenGL-specific strings but NOT `VulkanRenderer:` strings.
3. Confirm the standard OpenGL renderer works in the same test scenarios.

### Evidence Isolation
- Vulkan-specific log strings (`VulkanRenderer:`) should only appear in Vulkan builds.
- OpenGL-specific strings should only appear in OpenGL builds.
- Use `strings` on the binary to verify isolation: `strings Amiberry | grep -i "VulkanRenderer"` vs `strings Amiberry | grep -i "OpenGL"`.
