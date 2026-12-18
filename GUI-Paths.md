# Paths Panel

![PanelPaths](images/panel_paths.png)

Configures the directories and files Amiberry uses to locate ROMs, configurations, disk images, and other resources.

`amiberry.conf` and `amiberry.ini` are bootstrap settings files and are stored in Amiberry's platform settings location, not in the `Configs` path shown in this panel.

Each path entry shows a label, an editable text field, and a `...` browse button that opens a directory or file picker. Paths displayed in red indicate the directory or file does not exist on disk.

## Portable mode

On Windows and Linux desktop builds, the top of this panel includes a `Portable mode` toggle.

* It creates or removes the `amiberry.portable` marker next to the executable
* A restart is required before the full path layout changes over
* Portable mode resolves writable managed paths relative to the executable directory, not the current working directory
* The toggle is disabled if Amiberry cannot update files in the application directory
* If you want a self-contained Windows install in that case, use the official portable ZIP release
* Official Windows portable ZIP releases already include this marker by default
* macOS shows the control disabled, and Android does not expose it
* In an AppImage the control is disabled because the image is mounted read-only; create a sibling `<image filename>.home` directory instead (see [AppImage](Amiberry-directories#appimage))

## Relative paths

On desktop builds, the `Use relative paths` toggle below `Portable mode` controls how file and folder paths are saved.

* When enabled, paths inside the relative path base are saved as `./` paths, for example `floppy0=./Floppies/game.adf`, using forward slashes on every platform
* Paths outside the base stay absolute
* The base is the executable directory in portable mode, and the content home directory (the base content folder, or the default Amiberry folder) otherwise
* It applies to configuration files (floppies, hard drives, CD images, ROMs, and similar media) whether or not portable mode is on
* In portable mode, `amiberry.conf` path entries are also saved relative to the executable directory, so the whole folder can move to another drive letter or mount point
* Portable mode enables it by default; other installs start with it disabled
* `./` paths in configuration files are always resolved against the base when loading, regardless of this toggle. If such a path exists only in the current working directory, it resolves there instead
* `./` paths typed on the command line (for example `-0 ./game.adf` or `--cdimage ./disc.iso`) stay relative to the current working directory

## Base Content Folder

### Base content folder
* Optional bulk root for Amiberry's standard content directories
* When set, Amiberry derives the standard folders below from this root using the platform's normal naming convention
* Visual assets are stored in a separate `Visuals` / `visuals` subtree, not inside configuration files
* Edits are staged in the field until you click **Apply**
* If the selected root is missing managed folders, a dialog lists them and offers to create them or proceed as-is
* Editing an individual path below makes that entry an explicit override
* Clearing the field removes the bulk root and returns only the still-derived entries to their default locations, preserving any individual overrides
* This does **not** move the bootstrap location of `amiberry.conf` or `amiberry.ini`; it changes the managed content/config directories stored inside `amiberry.conf`

### Visuals root
* Read-only display of the detected visual assets root directory
* Themes, shaders, and bezels normally follow this root automatically unless individually overridden

## Main Paths

### System ROMs
* Directory where Kickstart ROM files are stored
* Amiberry scans this directory to populate the ROM list in the ROM panel

### Floppies
* Default directory opened when browsing for floppy disk images

### CD-ROMs
* Default directory opened when browsing for CD image files

### Hard drives
* Default directory opened when browsing for hard drive image files

### RP9 packages
* Default directory opened when browsing for RP9 packages

### Screenshots
* Directory where screenshots are saved when using the screenshot function

### Save states
* Directory where save state files (`.uss`) are stored and loaded from

## Support Files

### Configs
* Directory where `.uae` machine configuration files are saved and loaded
* Corresponds to the list shown in the Configurations panel

### NVRAM
* Directory for non-volatile RAM files used by CD32 and CDTV emulation

### Plugins override
* Optional directory for plugin files (for example capsimage, FloppyBridge drivers, and the optional `qemu-uae` PPC plugin), searched before the user and bundled plugin folders. See [Amiberry directories](https://github.com/BlitterStudio/amiberry/wiki/Amiberry-directories#plugins) for the full search order
* Below the field, the panel shows the user plugins folder (the `plugins` folder next to the executable in portable mode):
  * **Open** creates the folder if needed and opens it in the host file manager
  * **Install plugin...** copies a plugin file (`.dll` on Windows, `.dylib` on macOS, `.so` elsewhere) into that folder. If a plugin with the same name is installed, Amiberry asks before replacing it. Restart Amiberry to load the new plugin
* The user plugins folder is not available in the Mac App Store build

### Controllers DB
* Directory containing SDL game controller mapping files (`gamecontrollerdb.txt`)

### RetroArch config
* Path to the RetroArch configuration file (`.cfg`)
* Used to import RetroArch controller mappings

### WHDBoot
* Directory containing WHDLoad boot files (WHDLoad executable, JST, AmiQuit, boot-data.zip, and RTB files)

### WHDLoad archives
* Directory where WHDLoad game archives (`.lha`) are stored
* Used by the Quickstart panel's WHDLoad auto-config feature

## Visual Overrides

Only change these if you want a custom layout outside the standard Visuals root. Use **Reset to Defaults** to return to derived locations.

### Themes
* Directory containing Amiberry GUI theme definition files and assets

### Shaders
* Directory containing post-processing display shaders

### Bezels
* Directory containing display bezel overlays

## Actions

### Reset to Defaults
* Clears the optional Base content folder override
* Restores the platform-default directory layout

### Rescan Paths
* Creates any missing managed folders for the currently configured paths
* Rescans the ROM directory and updates the ROM list
* Reinitializes joystick/gamepad devices
* Recreates ROM symlinks

### Update WHDBooter files
* Downloads the latest WHDLoad executable, JST, AmiQuit, boot-data.zip, Kickstart RTB files, and the WHDLoad game database from the Amiberry GitHub repositories
* Shows download progress and byte counts, with a cancel button to abort

### Update Controllers DB
* Downloads the latest `gamecontrollerdb.txt` from the SDL_GameControllerDB repository and reinitializes joystick devices
* Shows download progress and byte counts, with a cancel button to abort

## Logging

### Enable logging
* Writes debug and diagnostic information to a log file
* Useful for troubleshooting emulation issues

### Log to console
* Also outputs log messages to the terminal/console in addition to the log file

### Logfile path
* Path to the log file where messages are written when logging is enabled
