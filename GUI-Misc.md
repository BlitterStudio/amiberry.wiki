# Miscellaneous Panel

![Miscellaneous](images/panel_misc.png)

The Miscellaneous panel contains a collection of general emulator behaviour settings, keyboard hotkeys, and keyboard LED mappings that do not belong to a specific hardware category.

## Options

The left column is a scrollable list of checkboxes.

### Untrap = middle button
* When enabled, pressing the middle mouse button releases the mouse from the emulator window

### Show GUI on startup
* Opens the configuration GUI automatically when Amiberry starts, before emulation begins
* A `.uae` or `.rp9` file dropped on the Amiberry window follows the loaded configuration's setting too: with the option off, the emulation starts at once. Before Amiberry 8.6.0, a file dropped on the GUI window always opened the GUI again

### Always on top
* Keeps the emulator window above all other windows on the desktop

### GUI always on top
* Keeps the configuration GUI window above all other windows on the desktop

### Synchronize clock
* Synchronises the emulated Amiga's real-time clock with the host system time

### One second reboot pause
* Adds a one-second delay when the emulated Amiga resets, mimicking real hardware behaviour

### Clipboard sharing
* Shares the clipboard between the emulated Amiga and the host operating system, in both directions
* Text and images are shared. AmigaOS programs see images as IFF ILBM. On the host they are PNG and BMP (and TIFF on macOS); on Windows, Amiberry publishes them as a standard bitmap that any program can paste
* Text is converted between the host's UTF-8 and the Amiga's ISO-8859-1, so accented letters arrive intact in both directions (Amiberry 8.6.0 and later). Typographic quotes and dashes reach the Amiga as their ASCII forms; other characters the Amiga cannot show become `?`
* The guest needs `clipboard.device` in `DEVS:`, as on any Workbench install. Copying something on the host while Amiberry is running makes it available to AmigaOS programs; on Windows this happens when you switch back to the Amiberry window

### Allow native code
* Lets Amiga programs run host code through the emulator's `uaelib` interface: host commands and shell sessions started from AmigaOS (ExecuteOnHost and similar host tools), and the renderer plugin's service transport. With the option off, these calls fail; reading the host clock still works
* Off by default, because any Amiga program could then run commands on the host. A change applies at once

### Native on-screen display
* Shows the status line with LED indicators (power, drives, etc.) when running in native chipset display modes

### RTG on-screen display
* Shows the status line with LED indicators when running in RTG (graphics card) display modes

### Log illegal memory accesses
* Writes a log entry whenever the emulated CPU attempts to access an invalid memory address

### Blank unused displays
* Blanks secondary monitors when the emulator is running in fullscreen mode

### Start mouse uncaptured
* Starts emulation with the mouse pointer free rather than captured inside the emulator window

### Start minimized
* Starts the emulator window in a minimized state

### Minimize when focus is lost
* Automatically minimizes the emulator window when it loses focus

### Master floppy write protection
* Enables write protection on all floppy disk images, preventing any writes regardless of individual drive settings

### Master harddrive write protection
* Enables write protection on all hard drive images, preventing any writes regardless of individual drive settings

### Hide all UAE autoconfig boards
* Hides all UAE expansion boards from the Amiga's autoconfig system

### RCtrl = RAmiga
* Maps the host Right Control key to the Amiga Right Amiga key

### Swap Backslash (\) and F11 keys
* Swaps the host F11 and \| keys before Amiga-side mapping. With this enabled, the host \| key produces the Amiga \ key (its natural label) and host F11 produces Amiga #.

### Swap End and Page Up keys
* Swaps the host End and Page Up keys before they reach the Amiga; useful on keyboard layouts where these keys are positioned differently.

### Power LED dims when audio filter is disabled
* Dims the on-screen power LED indicator when the Amiga audio filter is switched off, matching real hardware behaviour

### Capture mouse when window is activated
* Automatically captures the mouse pointer when the emulator window is clicked or brought into focus

### Debug memory space
* Enables a debug memory region for diagnostic purposes

### Force hard reset if CPU halted
* Automatically performs a hard reset of the emulated Amiga if the CPU enters a halted state

### A600/A1200/A4000 IDE scsi.device disable
* Disables the scsi.device for the built-in IDE controller on A600, A1200, and A4000 models

### Warp mode reset
* Enables turbo/warp mode during the reset sequence for faster booting

### Dark theme
* Switches the GUI appearance between the default light theme and the dark theme

### Alt-Tab releases control
* Reserves Alt-Tab for the host operating system and releases mouse capture when the emulator loses focus

### Ctrl+Alt releases capture
* Press Ctrl+Alt to release mouse capture (useful on laptops without a middle mouse button)

### Use RetroArch Quit Button
* Enables the RetroArch-style quit button mapping for exiting the emulator

### Use RetroArch Menu Button
* Enables the RetroArch-style menu button mapping for opening the GUI

### Use RetroArch Reset Button
* Enables the RetroArch-style reset button mapping for resetting the emulated Amiga

## Hotkeys

The right column provides fields for assigning keyboard shortcuts. Click `...` next to a field to capture a new key combination, or `X` to clear it.

These hotkeys belong to the current configuration. They are stored in the `.uae` file (`amiberry.open_gui=`, `amiberry.quit_amiberry=`, and so on) when you save the configuration in the [Configurations](GUI-Configurations) panel, and are not written to `amiberry.conf`. Changes you don't save are lost when Amiberry quits.

The defaults for Open GUI, Quit, Action Replay, and Full-window are set in [Global Settings](GUI-Global-Settings) and stored in `amiberry.conf`. A configuration uses those defaults unless it sets its own value.

Hotkeys refer to physical keys, so a letter key is always shown in upper case: pressing `q` records `Q`, and Shift+Q records `LShift+Q`. When editing a file by hand, keep letters in upper case, because the single lower-case letters `a`, `b`, `x`, and `y` refer to gamepad buttons.

Clearing Open GUI or Action Replay leaves the field empty, but the emulator still responds to F12 or Pause respectively.

### Open GUI
* Keyboard shortcut to open the configuration GUI (default: F12, set in Global Settings)

### Quit Key
* Keyboard shortcut to quit the emulator

### Action Replay
* Keyboard shortcut to activate the Action Replay cartridge (default: Pause, set in Global Settings)

### Full-window
* Keyboard shortcut to toggle between Windowed and Full-window modes

### Minimize
* Keyboard shortcut to minimize the emulator window

### Left Amiga
* Keyboard shortcut to simulate a Left Amiga key press

### Right Amiga
* Keyboard shortcut to simulate a Right Amiga key press

### Screenshot
* Keyboard shortcut or controller button to take a screenshot
* The default for new configurations is set with **Screenshot key** in [Global Settings](GUI-Global-Settings). It is empty by default, and a value saved in a configuration takes precedence
* The PNG is saved in the screenshots folder. The file is named after the DF0 disk image, else the CD image, else the WHDLoad archive, else the configuration. If that name already exists, `_1`, `_2` and so on is appended. With none of these, the name is `default`

### Debugger
* Keyboard shortcut or controller button to activate the built-in debugger

## Keyboard LEDs

Maps Amiga status LEDs to the host keyboard indicator lights.

### NumLock
* Selects which Amiga LED (none, POWER, DF0, DF1, DF2, DF3, HD, CD) is reflected by the NumLock keyboard indicator

### ScrollLock
* Selects which Amiga LED is reflected by the ScrollLock keyboard indicator

### CapsLock
* Selects which Amiga LED is reflected by the CapsLock keyboard indicator

## GDB server

These controls are in the right column, below the keyboard LEDs.

### GDB server
* Lets a GDB client debug the emulated 68k CPU over the GDB remote protocol. Connect from an m68k GDB with `target remote 127.0.0.1:2345`
* The server listens on 127.0.0.1 only and has no password: any program on this computer can connect and take full control of the emulation
* While the server is on, the CPU emulation runs on the main thread
* Saved in the configuration as `debugging_features=gdbserver`

### Port
* TCP port on 127.0.0.1 for the GDB client, from 1 to 65535. The default is 2345
* Saved in the configuration as `gdb_port`

While the emulation runs, a line below these controls says whether the server is listening, has a client connected, or cannot listen on the port. A change made while the emulation runs applies when it resumes. See [GDB Remote Debugging](GDB-Remote-Debugging) for the configuration options and client setup.
