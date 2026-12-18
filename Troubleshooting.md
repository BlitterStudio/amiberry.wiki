# Troubleshooting

This page collects common checks and links for diagnosing issues. If you do not find your answer here, see the [FAQ](FAQ).

## Performance or stutter

- Review the [FAQ](FAQ) performance entries first.
- Check CPU and chipset settings in [CPU](GUI-CPU) and [Chipset](GUI-Chipset).
- On slow systems, use the [Quickstart](GUI-Quickstart) **Compatibility** slider and try **Good compatibility (approximate)** before changing individual CPU/chipset settings.
- If you use RTG, confirm the configuration in [RTG](GUI-RTG).
- Try disabling JIT for compatibility testing or enabling it for speed, depending on the title.
- On low-power devices, reduce display features (scanlines, high resolutions) in [Display](GUI-Display), or enable auto resolution switching.
- If Amiberry shows a **Performance Warning**, the measured frame timing is below full speed for a sustained period. The warning can enable resolution autoswitching for you; this lowers rendering cost when the displayed Amiga screen allows it without changing emulation accuracy.
- The warning can be disabled from the popup, or manually in `amiberry.conf` with `slow_host_warning=no`.

### Android CPU performance (handhelds / big.LITTLE)

- For Android-specific setup problems, crash diagnostics and support info, see [Android → Troubleshooting](Android#troubleshooting).
- On big.LITTLE Android devices, emulation can run at full speed for a few seconds and then degrade (host CPU usage climbs, the frame rate drops and audio breaks up) once the system's launch CPU boost expires and the governor lowers the clock or moves the work onto an efficiency ("little") core.
- Amiberry counters this automatically. On Android 12+ it uses an [ADPF](https://developer.android.com/games/optimize/adpf) performance-hint session; otherwise it pins the emulation thread to the performance ("big") cores and raises its CPU-frequency floor (uclamp). This is controlled by `use_adpf` in `amiberry.conf` (see [Configuration options](Amiberry.conf-options#use_adpf)).
- Some handhelds run older kernels (for example, the Snapdragon 865 ships a 4.19 kernel) that support neither ADPF nor the uclamp frequency floor. On those devices no app can raise the CPU frequency from userspace — affinity pinning still applies, but it cannot lift the clock. If you still get stutter there, set the device's own power profile to **High performance** (or the equivalent), which is the only reliable fix.
- To confirm which path was taken, check the log with `adb logcat | grep -iE 'amiberry|ADPF|Pinned|uclamp'`. You will see either `ADPF: hint session active...` or `Pinned emulation thread to N performance core(s)...`.

### ARM64 JIT (Apple Silicon / AArch64 Linux / Android / Windows ARM64)

- ARM64 JIT is supported on macOS (Apple Silicon), Linux (AArch64), Android (AArch64) and Windows (ARM64).
- If a Workbench app/game hangs only with JIT enabled, test with JIT off first to confirm scope.
- On Windows ARM64, a security policy such as VBS/HVCI or Arbitrary Code Guard (common in VMs) can deny the executable memory the JIT needs. Amiberry then logs `ARM64: Windows RWX allocation denied` and runs without JIT.

#### Android-specific JIT notes

- JIT code memory uses RWX (read-write-execute) anonymous mappings. If SELinux denies `PROT_EXEC`, the log contains `VM: SELinux may be denying PROT_EXEC memory on this Android build`.
- On Android, run `adb logcat | grep -E 'amiberry|JIT|SELinux|avc'` to check for JIT-related issues.

### Wayland (Linux) stutter

- Wayland can introduce additional latency on some setups. If possible, compare behavior on Xorg.
- Ensure vsync and compositor settings are not forcing high latency.
 - If you use fractional scaling in the desktop environment, test with it disabled.

### AppImage (Linux) does not start

- **FUSE or mount error:** run the image with `--appimage-extract-and-run`. Do not install the legacy `libfuse2` package just for Amiberry; the image does not need it.
- **`GLIBC_2.35 not found`:** the AppImage needs glibc 2.35 or newer (Ubuntu 22.04 or later). Use Flatpak or a native package instead; never replace the system glibc.
- **`error while loading shared libraries: libOpenGL.so.0` (or `libwayland-client.so.0`, `libasound.so.2`, `libdbus-1.so.3`):** the AppImage uses the system's graphics, audio and D-Bus libraries. Install your distribution's OpenGL (libglvnd), Wayland client, ALSA and D-Bus runtime packages.
- **Update checks fail with a certificate error:** point `SSL_CERT_FILE` (or `CURL_CA_BUNDLE`) at your system CA bundle before launching the image.

See the [AppImage guide](https://amiberry.com/linux-packages#appimage) for details.

## Audio issues

- Verify output device and buffer settings in [Sound](GUI-Sound).
- Try increasing `default_sound_buffer` if you hear crackling.
- If using Bluetooth audio, try a wired output device for testing.
- Disable audio enhancements in the OS audio control panel if present.

### Audio crackle under load

- Increase audio buffer size in [Sound](GUI-Sound).
- Reduce CPU‑heavy options (e.g., high resolutions or scanlines).

### No audio output

- Confirm the selected output device in [Sound](GUI-Sound).
- Check that the system mixer is not muted and the device is the active default.
- If `SDL_AUDIODRIVER` is set in your environment, check that it names a driver that works on your system. When that driver is missing or unreachable, Amiberry tries SDL's own driver order and then SDL's dummy driver, which plays nothing.

## Input problems

- Confirm device selection and mappings in [Input](GUI-Input).
- For controller mappings, review [Setting up Input Controllers](Setting-up-Input-Controllers) and [Custom Events](Custom-Events).
- For keyboard-as-joystick, see [Setting up Keyboard Controllers](Setting-up-Keyboard-Controllers).

### Input latency feels high

- Try disabling vsync or compositor settings.
- Reduce frame pacing overhead by lowering scaling or resolution.
- On desktop Linux, test both Wayland and Xorg if available.

### Controller not detected

- Verify the controller is visible to the OS.
- On Linux, check `gamecontrollerdb.txt` is present under `controllers` and **Rescan Paths** in [Paths](GUI-Paths).
- Try unplugging/replugging the controller and restarting Amiberry.

### RetroArch mappings not applied

- Ensure the correct RetroArch `.cfg` file is selected in [Paths](GUI-Paths).
- Re-run **Rescan Paths** after updating controller configs.

## ROM and Kickstart errors

- Ensure ROMs are in the configured Kickstarts directory and detected by checksum.
- See [Kickstart ROMs (BIOS)](Kickstart-ROMs-(BIOS)) and [ROM Panel](GUI-ROM).

### ROM not detected

- Verify the ROM file is not zipped and has a correct checksum.
- Re-run **Rescan Paths** in the [Paths panel](GUI-Paths).
 - Make sure the ROM directory casing matches your OS (see [Paths and Files](Paths-and-Files)).

## WHDLoad issues

- Verify your WHDLoad archive is recognized and mapped.
- See [WHDLoad Auto-booting](WHDLoad-Auto-booting), [WHDLoad Booter FAQ](WHDLoad-Booter-FAQ), and [WHDLoad Panel](GUI-WHDLoad).

### WHDLoad title boots to Workbench

- Confirm the `.lha` is recognized in the WHDLoad database.
- Ensure WHDLoad boot files are present in the whdboot directory.
 - Check that the WHDLoad archive is in the configured WHDLoad path.

## Save state problems

- Save states have known limitations with some devices and settings.
- See [Savestates](GUI-Savestates) for compatibility notes.

### Save state fails to load

- Try launching the associated `.uae` config first, then load the state.
- Avoid JIT for save states if you encounter crashes.
 - Make sure the original game files are still in the same location.

## GUI and startup

### GUI does not open / immediate exit

- Temporarily move `amiberry.conf` aside to allow a fresh one to be generated.
- Check the log file for errors (`amiberry.log`).
- If using `-G` or `use_gui=no`, remove those to verify the GUI appears.

### Black screen on start

- Try a different default model in [Quickstart](GUI-Quickstart).
- Ensure a valid Kickstart ROM is selected in [ROM](GUI-ROM).
- Disable RTG temporarily and test with native display modes.

## CD / DVD Drives

### Physical Audio CD not detected (macOS)
- macOS mounts Audio CDs via `cddafs` which locks the drive. Amiberry uses a fallback to read the raw character filesystem.
- Make sure the CD is inserted and spun up in macOS *before* you launch the emulator so DiskArbitration can map it.

## Physical hard drives

### Physical Amiga-formatted disk fails to attach on macOS

- If the log shows `HDF '/dev/rdiskN' failed to open. error = 13`, macOS denied raw device access.
- First unmount the whole disk: `diskutil unmountDisk /dev/diskN`
- After the disk is unmounted, Amiberry will use `authopen` to automatically display a macOS authorization dialog requesting read/write access to the raw disk device.
- If you cancel the authorization dialog, the disk will not be attached. Simply try again from the GUI by selecting the physical disk again — the authorization prompt will reappear.
- Prefer mounting a disk image (`.hdf`, `.img`) over a live physical device when possible.
- See also [HDD Panel](GUI-HDD).

## Paths and logs

- Confirm directory locations in [Amiberry Directories](Amiberry-directories).
- Review the log file (`amiberry.log`) in your configured HOME path.
