# Amiberry for Android

Amiberry runs on Android phones, tablets, handhelds, Android TV boxes and Chromebooks. The Android version uses the same emulation core as the desktop builds. It has its own launcher with a Library of machines and media, a machine editor, an in-game menu, an on-screen Amiga keyboard, touch controls and gamepad shortcuts. It is built without the desktop's built-in (Dear ImGui) GUI, so the [Amiberry GUI](GUI-Quickstart) pages of this wiki do not apply to it.

> [!IMPORTANT]
> **Availability: Closed Testing, Ko-fi members only**
>
> Amiberry for Android is in **Closed Testing** on Google Play right now. Only [Ko-fi](https://ko-fi.com/midwan) backers can get it. Members with an active Ko-fi membership receive a 100% discount code that gives them access to the test builds. The same code still works when the final version is released, so members get the full version at no extra cost.
>
> Plans for the rollout:
>
> 1. **Closed Testing** (now): Ko-fi members only.
> 2. **Open Testing**: planned after the next Amiberry release.
> 3. **Public release** on Google Play some time after that, as a paid app. The price counts as a donation to the project. Only people without a membership pay it.
>
> The [Google Play listing](https://play.google.com/store/apps/details?id=com.blitterstudio.amiberry) only works for accounts that have access to the current testing track.

## Requirements

| | |
|---|---|
| Android version | Android 10 (API 29) or newer |
| CPU | 64-bit ARM (`arm64-v8a`) or `x86_64` (Chromebooks, PC-based devices, emulators). 32-bit ARM devices are not supported. |
| JIT | Available. ARM64 is the main target. |
| Kickstart ROM | Recommended. Without one, a model that needs only a Kickstart starts on the free AROS ROM that comes with the app. The CD32 and CDTV need their own ROMs. No Amiga ROMs or software come with the app. See [Kickstart ROMs (BIOS)](Kickstart-ROMs-(BIOS)). |

The same app runs on Android TV (it shows up in the TV launcher) and on ChromeOS.

## Getting started

1. Install Amiberry from Google Play (see the availability note above).
2. Start it. The first time you launch it, and after each update, Amiberry unpacks its data files behind the splash screen. This takes a moment.
3. Import your Kickstart ROMs: open the **Kickstart ROMs** page in the Library (under **System**), tap **Import ROMs…** and pick the files. If your ROMs come from Amiga Forever, import its `rom.key` file too. Until you import ROMs or dismiss it, the Library also shows a **No Kickstart ROMs** notice with an **Import ROMs…** button.
4. Play something. Open a disk, CD or WHDLoad file from a **Media** shelf and tap **Play**, tap **Play a File…** in the top bar to pick a file, or tap **New Machine** (+) to set up a machine from a model.

The **Kickstart ROMs** page lists each model and whether its ROM is installed. A model without its ROM is marked **ROM not installed**. It boots AROS in the meantime, except the CD32 and CDTV, which need their own ROMs.

## Storage and file access

### App storage folder

Amiberry keeps all of its files in its app storage folder:

```
/storage/emulated/0/Android/data/com.blitterstudio.amiberry/files/
```

**App Settings** → **Advanced** → **Storage** shows this path. You can copy files into these folders with a file manager or over USB instead of using **Copy to Amiberry library**:

| Folder | Contents |
|---|---|
| `ROMs` | Kickstart ROMs (`.rom`, `.bin`, `.a500`, `.a1200`, …) and the Amiga Forever `rom.key` |
| `Floppies` | Floppy images (`.adf`, `.adz`, `.dms`, `.ipf`, `.zip`, `.gz`, `.7z`) |
| `HardDrives` | Hard drive images (`.hdf`, `.hdi`, `.vhd`) |
| `CDROMs` | CD images (`.iso`, `.cue`, `.chd`, `.nrg`, `.mds`) |
| `LHA` | WHDLoad game archives (`.lha`, `.lzx`, `.lzh`) |
| `RP9` | [RP9 packages](RP9-Packages) |
| `Configurations` | `.uae` configuration files, one per saved machine |
| `SaveStates`, `Screenshots`, `InputRecordings`, `NVRAM`, `Videos` | Created while you use the emulator |
| `Visuals/Shaders`, `Visuals/Themes`, `Visuals/Bezels` | Custom shaders, GUI themes and bezels |
| `Controllers` | Controller mapping files |
| `WHDBoot` | WHDLoad booter support files. Kickstarts in `WHDBoot/save-data/Kickstarts` are also detected. |

Each media shelf also lists supported files you drop straight into `files/`.

**App Settings** → **Advanced** → **Folders** has a **Choose…** button for each content folder and a **Reset to default** button. The Library and the file pickers follow the change at once, and the emulator reads the same setting at its next start.

Android doesn't use [portable mode](Amiberry-directories#if-you-want-to-keep-the-portable-mode-behavior), and `amiberry.conf` is kept in a separate app-private settings folder. See [Amiberry Directories](Amiberry-directories#android).

### All Files Access

Amiberry doesn't ask for storage permission on startup, and the Library works without it.

- **Without it**, Amiberry works with its own app storage folder and with files you pick in the Android file picker. Android remembers access to a picked file, so a machine can keep using it where it is.
- **With it**, machines can use ROM, disk and hard drive files anywhere on your device storage, and Amiberry's own storage browser works.

The storage browser lists internal storage, Downloads and USB drives. It opens from **Copy to Amiberry library** → **Copy from device storage** on a media shelf and from **Browse device storage…** when you choose a disc image that needs its companion files. On devices with no Android file picker (Google TV) it replaces the picker. When it needs the permission, Amiberry explains why and opens the Android permission screen. The browser opens by itself when you come back with the access granted. **App Settings** → **Advanced** → **Storage** says whether All Files Access is granted.

### Using files where they are

Wherever you choose a disk, CD, hard drive or archive (the machine editor, **Machine setup**, the disk swapper, the in-game menu's **Drives** page and **Play a File…**), the chooser offers **Browse files…** and the matching files under **From Library**. Folder drives offer **Browse folders…**, and the hardfile chooser has **Create blank hardfile…**.

- A file you browse to is used where it is, without a copy. Writes to a writable image, such as an `.adf` or a hardfile, go back to that file.
- If the provider allows only reading, Amiberry offers **Attach read-only**.
- If Amiberry can't use the file where it is (for example, the provider only supplies a stream), it offers **Copy and attach** (**Copy and play** for **Play a File…**). The copy goes into the Library and the original doesn't change.
- WHDLoad archives picked this way are always copied into the Library.
- A `.cue`, `.mds` or `.ccd` image needs its track files. Choose it through **Browse device storage…** so Amiberry can open the whole set, and keep the files together.
- If a file moved or the access was revoked, the drive shows that the source is unavailable. Use **Locate file…** to reconnect it.

### Copying files into the Library

- **Copy to Amiberry library** on a media shelf has **Copy files**, **Copy a folder** and **Copy from device storage**. The originals stay where they are.
  - **Copy files** copies one or more picked files into the folder for their type, whichever shelf is open. An `.adf` goes to `Floppies` and an `.lha` to `LHA`.
  - **Copy a folder** scans a folder, including its subfolders, and copies every supported file. Afterwards you see how many files were copied and how many were unsupported or failed. Files with the same name are renamed instead of overwritten.
  - An `.lha` or `.lzh` archive without a `.slave` file is not a WHDLoad game. Amiberry warns about it after the copy.
- **Play a File…** starts a disk, CD or WHDLoad file. It plays the file where it is when it can, as described above.
- **Open with / Share:** you can open supported files with Amiberry from a file manager or another app.
  - `.uae` files are imported into `Configurations` and loaded.
  - `.rp9` packages are imported and launched.
  - Floppy images start on an A500, CD images on a CD32, and `.lha` archives through the WHDLoad booter.
  - ROMs and hard drive images are only imported.
  - If a game is already running, quit it from its menu first.

### Backup

Android's backup and device-transfer feature saves only your `Configurations` and `Controllers` folders and the launcher preferences. ROMs, disk images and other media are **not** backed up, so keep your own copies.

## The launcher

The app opens to the **Library**. It lists your saved machines, your media and your Kickstart ROMs, one list at a time. On a phone, the filter button at the top left of the Library chooses the list. In a window at least 600 dp wide (a tablet held upright, a Chromebook, a TV), the lists are shown in a side panel. From 840 dp (a landscape tablet, a wide Chromebook window, Android TV), the machine list also shows the selected machine's summary and actions in a second pane. A phone held sideways keeps the phone layout.

The top bar has **Play a File…**, **New Machine**, **Search** and the **App Settings** gear.

### Library

The list filter has three groups:

- **Machines**: **All Machines**, and one entry for each category your machines use.
- **Media**: **Recent**, **Floppy Disks**, **CDs**, **WHDLoad** and **Hard Drives**.
- **System**: **Kickstart ROMs**.

**Search** filters the list you are looking at. If Android stopped Amiberry while a game was in the background, the Library shows a **Resume last session** card with **Resume** and **Discard**.

#### Machines

A machine is a saved configuration. Each card shows the machine's name, category and a summary of its model, CPU, chipset and memory.

- Tap a card to open the machine in the editor.
- Tap the play button to start it.
- Long-press a card, or use its more-options button, for **Rename**, **Duplicate**, **Share** and **Delete**. **Share** is not offered on TV.

**New Machine** lists the models. A model is marked **boots AROS** or **ROM not installed** when its Kickstart is missing. A new machine starts from the model's preset and from your defaults in **App Settings**. Set a **Category** when you save it, and the Library groups machines by category.

A new machine opens on **Machine setup**. It shows the model, the Kickstart ROM it will use, a boot medium (a floppy in DF0, or a CD on a CD model) and the Port 2 device. If an imported ROM is not picked automatically, such as a patched or encrypted image, use **Choose ROMs…** to select the main ROM and, if needed, the extended ROM. **Storage settings** opens the **Storage** page for hard drives and other drives. On a phone, **More settings** opens the editor's page list. On wider screens the pages are listed beside **Machine setup**. **Save** and **Start** work from either view.

Unsaved edits to a machine are kept as a draft. Tap **Continue editing draft** in the Library to return to them, even when you changed only media or input. If opening another machine would replace the draft, Amiberry asks first, and **Continue editing** takes you back to it.

#### Media shelves

Each shelf lists the files of one kind from its folder: **Floppy Disks**, **CDs**, **WHDLoad** and **Hard Drives**. **Copy to Amiberry library** adds files. Tap a file for its actions:

- **Play** starts a disk in an A500 (or in another model with a floppy drive when no A500 can start), a CD in a CD32 or CDTV, and a WHDLoad archive through the [WHDLoad booter](WHDLoad-Auto-booting), which chooses the hardware.
- **Play in…** loads one of your saved machines and puts the disk in DF0 or the CD in its CD drive. Its hardware, hard drives and other disks stay as saved. WHDLoad archives don't have this action.
- **Delete** removes the file.

Hard drive images can only be deleted here. Mount them in a machine's **Storage** page.

If the WHDLoad files a game needs are missing, Amiberry offers to download them before it plays. You can also download them from **App Settings**. A per-game `.uae` file wins over the WHDLoad database. Your port choices and on-screen controls replace the ports the booter assigns, unless the per-game file sets them.

**Recent** lists what you played. Tap an entry to play it again, or open its actions to **Play in…** a machine or remove it. An entry is dimmed when a file it uses is gone or when its Kickstart is not installed. **Clear Recent** empties the list. The files themselves stay.

#### Kickstart ROMs

This page shows which models can start with the ROMs you have, an **Import ROMs…** button, and the ROM files in the `ROMs` folder, each with a delete action. The built-in AROS ROM can't be deleted. To use Amiga Forever ROMs, import its `rom.key` file with them.

### Machine editor

The editor has seven pages. On a phone, the page list comes first, and **Back** or the toolbar's back arrow returns to it. From the page list, or on a wide window, the back arrow returns to the Library. On wide windows and TV, the pages are listed down the left. A page with unsaved edits has a dot.

| Page | Contents |
|---|---|
| **Overview** | **Amiga model**, **Compatibility**, the machine's name and description, the **Kickstart ROM**, a memory summary and the DF0 and DF1 drives |
| **Hardware** | CPU, FPU, chipset, memory, ROMs, RTG board, expansion boards and accelerator board. Expert options are in collapsed **Advanced** sections. |
| **Display & Sound** | Resolution, correct aspect ratio, auto-crop, scaling, native shader, bezel, volumes and drive sounds |
| **Input** | Port devices, the left stick as mouse, on-screen controls, custom controls, keyboard shortcuts and the parallel port adapter |
| **Storage** | Kickstart ROM, floppy drives DF0 to DF3 with their drive type, CD image, hard drives and the disk swapper |
| **Ports & Misc** | Status line, copy protection dongle, startup, host integration, write protection, compatibility and debugging options |
| **All Settings** | Every option the launcher can edit, grouped as the emulator groups them, with a search field and an **Only changed** switch. The search also finds editor sections and actions such as **Custom controls**, **Disk swapper** and **Add directory**. |

- **Amiga model** sets the CPU, chipset and memory to the model's defaults. **Compatibility** sets how exactly the preset emulates the machine, from **Best compatibility (cycle-exact)** and **Good compatibility (approximate)** to **Less compatible (faster CPU)**, **Low compatibility (fastest CPU)** and **Low compatibility (JIT)**. A model offers the levels that apply to it, and a new machine starts at the approximate level where the model has one. If you edit a setting the level sets, **Compatibility** shows **Custom (edited)**.
- Changing the model keeps the inserted disks and CD. A medium the new model has no drive for is ejected, and a message offers **Undo**.
- Combinations that can't work are fixed for you, and a **Settings adjusted** note lists what changed. For example, AGA needs a 68020 or newer CPU.
- **Native Shader** offers the built-in shaders (`none`, `tv`, `pc`, `lite`, `1084`) plus any `.glslp` or `.glsl` files in `Visuals/Shaders`. It applies to native Amiga screens only, not to RTG screens.
- **Expansion boards** on the **Hardware** page can add, configure and remove boards. Boards are built when the emulation starts.
- On phones and tablets, the **Input** page shows the on-screen controls right after the port assignments. **Parallel port adapter**, **Keyboard shortcuts** and the controller and mouse options start collapsed.
- **Input** → **Custom controls** maps the controls of a joystick port to Amiga actions, alone or with the hotkey held.
- **Storage** → **Hard drives** is at the top of the page. **Add hardfile** mounts a hardfile with its geometry, controller and unit, and its chooser has **Create blank hardfile…** for a raw or dynamic VHD image in `HardDrives`. **Add other drive** adds a host folder, an archive, a CD drive or a tape drive. Tap a drive to expand its settings, or remove it with its delete button. Physical drives can't be mounted, because Android gives apps no raw access to block devices. Browsing device folders needs [All Files Access](#all-files-access).
- **Storage** → **Disk swapper** holds the disk list that the in-game menu's swapper uses.

The top bar has **Save** and a **⋮** menu with **Review changes**, **Save as…**, **Revert** and **Quick setups…**. The save dialog takes a name, a description and a category. A name can't contain `/`, `\` or `:` or start with a dot.

- **Review changes** lists what you changed from the saved file. For a new machine it lists the changes from the model's preset. Each entry has **Revert**, and **Discard all** undoes everything.
- **Quick setups** apply a group of settings in one tap: **Pixel perfect** (integer scaling with resolution autoswitch) or **Touch controls** (the on-screen joystick and keyboard).
- **Start** launches the machine. If you have unsaved changes, Amiberry asks whether to save them first.

### App Settings

The gear in the Library opens **App Settings**. It has these pages, and a search field that covers all of them:

| Page | Contents |
|---|---|
| **Appearance** | The emulator's visual settings, **App theme** (follow system, light or dark) and **Use Material You colors** on Android 12 and newer |
| **Defaults for new machines** | Controller and mouse defaults, default shortcut keys, display and sound defaults, **Remembered controls**, and **WHDLoad** with the **Download WHDLoad files** button |
| **Advanced** | Logging, **Folders**, the **Storage** location, the **Library** options (show the Kickstart ROM advice again, **Clear Recent**) and other `amiberry.conf` settings |
| **About & Licences** | The version, links to the source code, this wiki, Discord and the [privacy policy](https://amiberry.com/privacy-policy), credits, the license and a **Support info** block |

Changes to emulator settings are written to `amiberry.conf` at once. See [amiberry.conf options](Amiberry.conf-options).

**Copy support info** copies the app version, Android version, CPU ABI, device model, whether All Files Access is granted, and the storage path. Paste this into bug reports.

**Remembered controls** are the port devices and on-screen controls the machines you ran last used. A new machine starts from them, and **Reset to the device's defaults** clears them.

## The in-game menu

The in-game menu replaces the desktop GUI during emulation. Open it with:

- The Android **Back** button or gesture. If the on-screen keyboard is open, Back closes it first.
- A **two-finger swipe down** on the screen.
- **Start** or **Guide** on a game controller. If you choose Start as the on-screen keyboard toggle button, Start toggles the keyboard instead and Guide still opens the menu.
- **F12** on a physical keyboard. To use another key, change **Open settings** on the **Input** page of the machine editor (under **Keyboard shortcuts**), or its default in **App Settings** → **Defaults for new machines**.

The media and save state hotkeys open the menu at the matching page. Emulator messages and the missing-disk requester (**Locate…**, **Skip**, **Eject**) also appear as native dialogs.

| Item | What it does |
|---|---|
| **Resume** | Closes the menu and continues |
| **Pause** | Closes the menu with the emulation paused |
| **Drives** | Inserts and ejects floppy disks and CDs, and fills or clears the disk swapper slots |
| **Save states** | Saves and loads numbered slots, which show a screenshot and the save time. **Save state as…** and **Load state…** use named state files. |
| **Controls** | Shows the Port 1 and Port 2 devices with **Swap ports**, switches the on-screen joystick and keyboard, **Show keyboard**, **Mouse speed** and **Analog joy-mouse speed** |
| **Settings** | Volume, Paula volume, CD volume, CPU speed, native shader and auto-crop. These changes apply to the session only. |
| **All settings** | Every machine setting that can change while it runs. Changes that need a reset or restart wait until you apply them with **Reset with changes** or **Restart with changes**. |
| **Reset**, **Hard reset** | Restart the Amiga. Both ask first. |
| **Quit to launcher** | Stops the emulation and returns to the Library. It asks first. |

Saving over a used state slot or a named state also asks first. Port changes in **Controls** apply to the session. The on-screen controls you switch there are kept for the next launch.

## Controls during emulation

### Touch controls

With a touchscreen, the default setup puts the **mouse on Port 1** and the **On-screen joystick on Port 2**:

- **On-screen joystick** (bottom left): an arcade-style stick. Drag the knob to move it.
- **Fire buttons** (bottom right): two buttons for fire 1 and fire 2. Multi-touch works, so you can move and fire at the same time.
- **Keyboard button**: the green **KB** button next to the fire buttons shows or hides the on-screen keyboard. Hide it with **Keyboard button on the on-screen joystick** on the **Input** page.

Touches outside the on-screen controls work like a **laptop trackpad**. The Amiga pointer moves relative to your finger, not to the spot you touch:

| Gesture | Action |
|---|---|
| Drag one finger | Move the mouse pointer |
| Tap | Left click |
| Tap, then touch again quickly and drag (or hold) | Hold the left button and drag |
| Two-finger tap | Right click |
| Hold two fingers still, then drag | Hold the right button and drag |
| Swipe two fingers down | Open the in-game menu |

The on-screen controls need a touchscreen. On devices without one, Amiberry turns them off automatically.

### Android TV

On a new installation, Android TV starts without the touch overlays. The on-screen joystick and the KB button are off, and Port 2 is set to a controller. While no controller is connected, the remote's D-pad moves the Port 2 joystick and OK fires. Back still opens the in-game menu. Connecting a controller hands Port 2 back to it. A one-time hint tells you this.

### On-screen keyboard

The on-screen keyboard is a native Amiga keyboard that shows over the running game. **Include numeric keypad** adds the keypad and makes the keys smaller so everything fits.

- Open it with the **KB** touch button, **Show keyboard** in the in-game menu, or the controller toggle button. By default the toggle is **Left stick (L3)**. Change it with **On-screen keyboard toggle button** on the **Input** page. Choose **None (disabled)** to give that button back to the game.
- Modifier keys such as Shift stay down after you tap them and come up after the next key.
- With a controller, the D-pad or left stick moves between keys, **South** (A / Cross) presses the selected key, and **East** (B / Circle) closes the keyboard.
- **Back** and the red **Hide** key above the arrow keys also close it.
- In portrait, the keyboard docks at the bottom and the Amiga picture moves up above it.

### Game controllers

Bluetooth and USB controllers are supported. Assign them to a port as **Controller 1** or **Controller 2** in **Port 1 device** or **Port 2 device** on the **Input** page. For detailed mapping, see [Setting up Input Controllers](Setting-up-Input-Controllers) and the [Input Mapping Guide](Input-Mapping-Guide).

**Port 2 left stick as mouse** lets one controller handle both mouse and joystick:

- The left stick moves the Amiga mouse pointer.
- **L1** and **R1** are the left and right mouse buttons.
- The D-pad and face buttons stay on the Port 2 joystick.

This option only appears when a controller is on Port 2 and the mouse is on Port 1.

### Physical mouse and keyboard

- **USB and Bluetooth mice** work.
  - Android sends absolute mouse positions, so the pointer stops when the host cursor reaches the screen edge. Move the mouse back to continue.
- **Physical keyboards** pass key positions straight through, so set the matching keymap in AmigaOS for non-US layouts (for example, German QWERTZ).
- **On Chromebooks and other desktop-style devices:**
  - Amiberry opens as a landscape, tablet-sized window.
  - A light tap on the touchpad doesn't send a stray Enter key to the Amiga.

## Performance

- On ARM64 devices, **JIT** gives the biggest speed boost for 68020+ configurations. It doesn't work with cycle-exact or 24-bit addressing.
- On big.LITTLE devices, Amiberry keeps the emulation on the fast CPU cores. It uses ADPF on Android 12+ and core pinning otherwise. See [Troubleshooting](Troubleshooting#android-cpu-performance-handhelds--biglittle) and the `use_adpf` option in [amiberry.conf options](Amiberry.conf-options#use_adpf).
- If performance is poor, lower the machine's **Compatibility** level to **Less compatible (faster CPU)** or **Low compatibility (JIT)**, use a simpler shader, and avoid high RTG resolutions.
- Sending Amiberry to the background pauses emulation and sound. Both resume when you return to it. Amiberry also saves the session at that point. If Android stops the app, the Library offers **Resume last session** the next time you open it.

## Differences from the desktop builds

These features are not available on Android:

| Feature | Notes |
|---|---|
| Built-in (Dear ImGui) GUI | Not included. The launcher, the machine editor, the in-game menu and App Settings replace it. |
| ZZ9000 FLAC, Ogg Vorbis, MPEG-2, WebM and Matroska | FFmpeg is not included. The ZZ9000 offers MP3, JPEG, PNG, WebP and MPEG-1. |
| ZZ9000 crypto offload | `USE_ZZ9000_CRYPTO` is off |
| Genlock video and camera input | `USE_VIDEOGRAB` and FFmpeg are off |
| `uaenet` (pcap/TAP) networking | Not supported. The built-in SLIRP stack and `bsdsocket.library` are still included. |
| MIDI | No host MIDI backend |
| Physical drives as hard drives | Android gives apps no raw access to block devices |
| PowerPC accelerator boards / [QEMU-UAE PPC plugin](QEMU-UAE-PPC-Plugin) | Not supported |
| [IPC socket](IPC-Socket-support) | Desktop only |
| [GPIO LEDs](Using-GPIO-pins-for-LEDs) | Linux only |
| Portable mode, built-in updater, windowed mode | Not applicable |

Options for host windows, devices, serial ports, MIDI and PowerPC do not apply on Android, and the editor does not show them.

When the display reports only its native resolution, Amiberry adds extra RTG (Picasso96) screen modes up to 2560×1440. These modes have an `ANDROID` suffix in the mode list.

## Troubleshooting

- **"Emulator stopped unexpectedly"**: the launcher shows this when the emulator crashed during the last session. Tap **Copy diagnostics** and include the copied text in your bug report, together with **App Settings** → **About & Licences** → **Copy support info**.
- **"Setup failed"** at startup means the data files couldn't be unpacked, usually because the device is low on storage. Free some space and tap **Retry**.
- **A machine is marked "ROM not installed"**: Amiberry didn't recognize a Kickstart ROM for that model. Check the **Kickstart ROMs** page in the Library, and see [Kickstart ROMs (BIOS)](Kickstart-ROMs-(BIOS)). Until you import it, the machine boots AROS where AROS can stand in, and the CD32 and CDTV won't start.
- **Logs:** connect the device with USB debugging enabled and run `adb logcat | grep -iE 'amiberry|SDL'`. For JIT and CPU-performance logs, see [Troubleshooting](Troubleshooting).
- Report bugs on [GitHub Issues](https://github.com/BlitterStudio/amiberry/issues) or on [Discord](https://discord.gg/wWndKTGpGV).

## Building from source

See [Compile from Source → Android](Compile-from-source#android).
