# Quickstart Panel

![PanelQuickstart](images/panel_quickstart.png)

The Quickstart panel provides a fast way to start emulating an Amiga by selecting a hardware model and loading a disk, CD, or WHDLoad game — without needing to configure individual hardware settings manually.

The [Play](https://github.com/BlitterStudio/amiberry/wiki/GUI-Play) panel, where the GUI opens by default, picks the model for you from the content you choose. Its **Open Quickstart** and **Change model...** buttons lead here. Quickstart is listed in the sidebar only when **Expert settings** is on.

## Emulated Hardware

When an RP9 package is loaded, hardware settings are locked to the package configuration and disabled here until the package is ejected.

### Model
* Selects the Amiga model to emulate
* Available models: Amiga 500, Amiga 500+, Amiga 600, Amiga 1000, Amiga 1200, Amiga 3000, Amiga 4000, Amiga 4000T, CD32, CDTV, American Laser Games / Picmatic, Arcadia Multi Select system, Macrosystem
* Changing the model automatically applies appropriate CPU, chipset, memory, and drive defaults

### Configuration
* Selects a sub-configuration variant for the chosen model (e.g., different memory or chipset options)
* Available options depend on the selected model

### Compatibility
* Trades emulation accuracy for lower host CPU usage.
* **Best compatibility (cycle-exact)** is the most accurate and usually the heaviest option.
* **Good compatibility (approximate)** keeps broad compatibility while reducing CPU load; this is the recommended first step on slower systems such as Raspberry Pi 4.
* Faster settings reduce compatibility further, and A1200/CD32-style models can also expose a JIT option.
* Changing this slider immediately reapplies the Quickstart hardware defaults for the selected model and configuration.

### NTSC
* Enables NTSC video mode (60 Hz) instead of the default PAL (50 Hz)

## Emulated Drives

### DF0 / DF1 (Floppy Drives)
* Checkbox enables or disables the drive
* **Select file** — opens a file browser to choose a floppy disk image (`.adf`, `.adz`, `.dms`, `.ipf`, `.zip`, `.7z`, `.lha`, `.lzh`, `.lzx`, `.fdi`, `.scp`, `.wrp`, `.dsq`, `.gz`, `.xz`, `.hdf`, `.img`, and others)
* Drive type combo — selects the floppy drive type (e.g., 3.5" DD, 3.5" HD, or FloppyBridge variants)
* **Write-protected** — marks the inserted disk as read-only
* **?** — displays information about the currently inserted disk image
* **Eject** — removes the disk from the drive
* File path combo — shows recently used disk images; select one to insert it directly

For CD-based models (CD32, CDTV), the second drive slot is replaced by a CD drive:

### CD Drive
* **Select file** — opens a file browser to choose a CD image (`.cue`, `.bin`, `.iso`, `.ccd`, `.mds`, `.chd`, `.nrg`)
* **Eject** — removes the CD image
* File path combo — shows recently used CD images and any physical CD drives detected on the host

## WHDLoad auto-config

Configures a WHDLoad game to launch automatically without manual hard drive setup.

### Select file
* Opens a file browser to choose a WHDLoad game archive (`.lha` or `.lzh`)
* Selecting a file automatically configures the emulated hardware for that game

### Eject
* Clears the currently selected WHDLoad game

### WHDLoad file combo
* Shows recently used WHDLoad archives; select one to load it directly

## RP9 package

Loads a Cloanto RetroPlatform (`.rp9`) package archive containing disk images, configurations, and metadata.

### Select file
* Opens a file browser to select an RP9 package file (`.rp9`)
* Loading an RP9 package configures emulation automatically and locks the Quickstart hardware controls to the package settings

### Eject
* Unloads the active RP9 package and resets Quickstart hardware settings to defaults

## Mode

### Start in Quickstart mode
* When enabled, the GUI opens on the Quickstart panel instead of the [Play](https://github.com/BlitterStudio/amiberry/wiki/GUI-Play) panel when no configuration is loaded and emulation is not running, and turns **Expert settings** on. Quickstart's defaults are applied at the same time

## Set Configuration
* Applies the selected model and configuration to the current emulation settings (or resets to defaults if an RP9 package is loaded)
* Use this after changing the model or configuration to ensure all hardware defaults are applied before starting

## Buttons at the bottom of the GUI

These buttons are visible on every panel.

### Shutdown
* Shuts down the host system by running `sudo poweroff`, so the user needs passwordless sudo
* Hidden by default. Set `disable_shutdown_button=no` in `amiberry.conf` to show it (see [Amiberry.conf options](Amiberry.conf-options))
* Not available on macOS and iOS

### Reboot
* Cold reset of the emulated Amiga with the current settings

### Quit
* Exits Amiberry

### Stop / Reload
* While emulation is running, the button reads **Stop**. It stops emulation and returns to the GUI, with Amiberry still running
* When emulation is not running, it reads **Reload**
* Either way, it reloads the current configuration from disk, so unsaved changes are lost. Use it to change a setting that cannot be changed while emulation is running, without quitting Amiberry
* It does not start emulation again. Press **Start** for that
* Before Amiberry 8.6.0 the button was always labelled **Reload**

### Start / Resume
* **Start** begins emulation with the current settings. While emulation is running, the button reads **Resume** and returns to it

### Help
* Shows the help text for the panel you are in
