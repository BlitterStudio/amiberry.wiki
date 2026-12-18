# WHDLoad Panel

![WHDLoad](images/panel_whdload.png)

The WHDLoad panel provides automatic configuration for WHDLoad game archives. Select an LHA file and Amiberry matches it against the WHDLoad JSON booter database (`whdload_db.json`) and reads slave metadata to configure the emulated Amiga automatically for that game.

## WHDLoad auto-config

### Select file
* Opens a file browser to choose a WHDLoad archive (`.lha` or `.lzh`; `.lha` remains the recommended RetroPlay format)
* After selection, Amiberry matches the archive against the WHDLoad JSON booter database and reads the slave file to populate the fields and configure the emulator automatically
* Display settings from the database are applied if **JSON display overrides** is enabled in [Global Settings](GUI-Global-Settings) (previously named XML display overrides)

### Eject
* Clears the currently loaded WHDLoad archive and resets all auto-configured fields

### Recently used dropdown
* Shows a list of recently loaded WHDLoad archives for quick re-selection

## Game Information

These fields are read-only and populated automatically when an archive is loaded.

### Game Name
* The name of the game as read from the WHDLoad slave

### UUID
* The unique identifier for the selected game variant

### Slave Default
* The default slave filename specified in the archive

### Slave Libraries
* When checked, uses slave-specific library files from the archive instead of the global WHDLoad libraries

### ExpChip
* Passes WHDLoad's `EXPCHIP` option, so the slave's expansion memory is allocated in Chip RAM instead of Fast RAM
* Set automatically for games the database marks as needing it (for example City Connection [AGA]); you can also tick it by hand
* Available in Amiberry versions after 8.5.0

### Slaves
* Dropdown listing all available slave files found in the archive
* Select a different slave to switch between game variants or versions

### Slave Data path
* The data path used by the selected slave, read from the slave file

### Custom
* Passed to WHDLoad as its `CUSTOM` option, a text the slave reads
* Filled from the game icon's `CUSTOM` tooltype when the icon has one (Amiberry 8.6.0 and later)

### Custom Fields
* Opens a dialog with the `CUSTOM1` to `CUSTOM5` values passed to WHDLoad
* Only enabled when an archive is loaded
* Options the slave declares appear as checkboxes or drop-down lists. In Amiberry 8.6.0 and later, the other fields take a number; the game's readme says what they do (for example `CUSTOM3=1`). 0 leaves a field unset
* Values set in the game icon's tooltypes are filled in (Amiberry 8.6.0 and later)
* A configuration saved under the archive's name (for example `AlienBreed3D2_v1.1_AGA_0280.uae` in the Configurations folder) keeps the values as `whdload_custom1` to `whdload_custom5`. The booter loads that configuration the next time the archive starts

## Global options

Settings that apply to all WHDLoad games.

### Button Wait
* Waits for a button press before starting the game, giving time to read any splash screen or instructions

### Show Splash
* Shows the WHDLoad splash screen during startup

### Config Delay
* Number of seconds to wait before starting the game after the splash screen; use the `+` and `-` buttons to adjust

### Write Cache
* Caches disk writes for better performance; less safe than writing immediately

### Quit on Exit
* Returns to the emulator GUI when the game exits via WHDLoad's quit mechanism
