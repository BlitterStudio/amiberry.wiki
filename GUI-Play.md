# Play Panel

The Play panel is the starting point of the desktop GUI. It sets up Kickstart ROMs on first run, picks a machine for a game or disk you choose, and sets the display defaults. When no configuration is loaded and emulation is not running, the GUI opens on this panel, unless **Start in Quickstart mode** is enabled in the [Quickstart](https://github.com/BlitterStudio/amiberry/wiki/GUI-Quickstart) panel.

The Android app has no Play panel. Its launcher chooses content and runs first-time setup, and the in-game GUI opens on [Configurations](https://github.com/BlitterStudio/amiberry/wiki/GUI-Configurations) instead.

## Simple and expert sidebar

The **Expert settings** checkbox under the sidebar's search field selects which panels the sidebar lists.

* With it off (simple mode), the sidebar lists only Play, Configurations, Display, Input, Paths and About, in that order
* With it on, the sidebar lists every panel, grouped into collapsible sections (General, Hardware, Storage, Expansion, Output, Input / IO, Utility)
* Turning it off while an expert-only panel is open returns to the Play panel
* Buttons that open another panel from Play (**Open Quickstart**, **Change model...**, **Edit storage...**, **Open ROM settings**) turn expert settings on
* The choice is stored in `amiberry.ini` as `PlayExpertSettings`. It is off on a new installation

## First-run setup

Shown until you click **Done**. After that, a **Show first-run setup** button at the bottom of the panel brings it back. The choice is stored in `amiberry.ini` as `PlaySetupDismissed`.

### Kickstart ROMs
* Says whether original Kickstart ROMs were found. If only the bundled AROS ROM was found, it suggests adding original Kickstart ROMs, which are more compatible, and rescanning

### ROM folder
* Shows the current ROM folder

### Choose ROM folder...
* Selects a new ROM folder, saves it to `amiberry.conf` and rescans the ROMs

### Rescan ROMs
* Scans the ROM folder again

### Open ROM settings
* Opens the [ROM](https://github.com/BlitterStudio/amiberry/wiki/GUI-ROM) panel

## Play

### Choose content...
* Opens a file browser for a configuration (`.uae`), an RP9 package, a floppy image, a WHDLoad archive, a CD image or a hardfile

### Choose folder...
* Selects a folder as WHDLoad content. When the WHDLoad database has no match, WHDBooter looks for `.slave` files in the folder

### Open Quickstart
* Opens the [Quickstart](https://github.com/BlitterStudio/amiberry/wiki/GUI-Quickstart) panel. Shown only while no content is selected

### Detected content

After you choose a file or folder, the panel shows the file name, the detected type and a hint for the next step. The type comes from the file extension:

| Extension | Detected as | Machine used |
|---|---|---|
| `.uae` | Configuration | The configuration's own settings |
| `.rp9` | RP9 package | The machine and media in the package |
| `.adf`, `.adz`, `.ipf`, `.dms`, `.fdi`, `.scp`, `.wrp`, `.dsq`, `.gz`, `.xz` | Floppy | Amiga 500, or Amiga 1200 when the file name contains `AGA` as a separate word |
| `.lha`, `.lzh`, `.lzx`, or a folder | WHDLoad | Amiga 1200, then WHDLoad auto-configuration can change it |
| `.cue`, `.bin`, `.iso`, `.ccd`, `.mds`, `.nrg` | CD | CD32 |
| `.hdf`, `.hdz`, `.hda`, `.vhd` | Hardfile | Amiga 1200 with 4 MB Fast RAM |
| `.zip`, `.7z` | Ambiguous | Choose **Use as WHDLoad** or **Use as Floppy** |
| `.img` | Ambiguous | Choose **Use as Floppy** or **Use as hardfile...** |
| `.chd` | Ambiguous | Choose **Use as CD** or **Use as hardfile...** |

For floppy, WHDLoad, CD and hardfile content, Play applies the Quickstart model shown in the table with **Good compatibility (approximate)**. For CD content, the hint suggests a CD32 or CDTV setup.

When the type is known, the panel shows the machine it will use (**Will use**) and a short hardware summary (**Hardware**). After the setup is applied, **Configured** summarises the resulting machine: model, CPU, chipset, Chip RAM and Fast RAM.

### Apply setup
* Applies the machine and attaches the content:
  * A configuration is loaded
  * An RP9 package is loaded, and its floppies are inserted
  * A floppy goes into DF0. An archive with several disk images fills the [Disk Swapper](https://github.com/BlitterStudio/amiberry/wiki/GUI-DiskSwapper) and inserts the first disk into DF0
  * A WHDLoad archive or folder is set up through WHDLoad auto-configuration
  * A CD image is set up for the CD32
  * A hardfile is added to the [Hard drives/CD](https://github.com/BlitterStudio/amiberry/wiki/GUI-HDD) list
* **Start** at the bottom of the GUI also applies the setup when it has not been applied yet, so you can choose content and press Start directly
* Loading a configuration or applying a Quickstart setup clears the Play selection

### Change model...
* Opens the Quickstart panel. If you change the model, configuration or compatibility there, Play uses your choice instead of its own suggestion when it applies the setup. For WHDLoad content your choice is passed on to the auto-configuration; for a CD image, the image is mounted without the CD32 auto-configuration
* Not shown for RP9 packages, which define their own machine

### Edit storage...
* Shown for hardfiles. Applies the setup, then opens the Hard drives/CD panel so you can edit the hardfile entry

## Display defaults

These settings change the current configuration. Play applies them again after it applies content, including WHDLoad auto-configuration, but not when it loads a `.uae` configuration.

### Screen mode
* **Windowed** or **Full-window** (borderless, filling the desktop)
* Fixed to Full-window under KMSDRM

### Scaling
* The same choices as **Scaling method** in the [Display](https://github.com/BlitterStudio/amiberry/wiki/GUI-Display) panel: Auto, Nearest, Linear, Integer, Stretch
* Choosing **Integer** also sets **Resolution autoswitch** to Always On, which integer scaling needs to land on exact multiples. Any other choice turns Resolution autoswitch off

### AutoCrop
* Automatically crops black borders, as **Auto Crop** in the [Filter](https://github.com/BlitterStudio/amiberry/wiki/GUI-Filter) panel does. Turning it on turns Manual Crop off
* An RP9 package that sets its own picture area keeps that crop instead

### Shader
* The shader for native Amiga screen modes, from the same list as the Filter panel's Native Display Shader. The RTG shader is not changed

### Apply now
* Applies these settings to the current configuration

### Save defaults
* Applies the settings and saves them to `amiberry.conf` as the defaults for new configurations: `default_fullscreen_mode`, `default_scaling_method`, `default_gfx_autoresolution`, `default_auto_crop` and `shader` (see [amiberry.conf options](https://github.com/BlitterStudio/amiberry/wiki/Amiberry.conf-options))
