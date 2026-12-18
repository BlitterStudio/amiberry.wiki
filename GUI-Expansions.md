# Expansions Panel

![Expansions](images/panel_expansions.png)

This panel configures expansion boards, CPU accelerator cards, and miscellaneous expansion devices for the emulated Amiga. Changes to most settings require a restart of the emulation.

## Expansion Board Settings

This section is disabled while emulation is running.

### Category dropdown
* Filters the board list by expansion type. Categories:
  * `Built-in / Internal`
  * `SCSI Controllers (AutoConfig)`
  * `IDE Controllers`
  * `SASI Controllers`
  * `Custom / Other`
  * `PCI Bridge Boards`
  * `x86 Bridge Boards`
  * `RTG Graphics Cards` — includes emulated ZZ9000 RTG variants (Zorro II and Zorro III), see [ZZ9000 RTG Card](ZZ9000-RTG-Card) for details
  * `Sound Cards`
  * `Network Cards`
  * `Floppy Controllers`
  * `x86 Expansion Boards`

### Board dropdown
* Selects the expansion board to configure from the filtered list.
* Boards that are currently enabled are marked with `*` (single instance) or `[N]` (multiple instances).
* Board names include the manufacturer name in parentheses where available.

### Unit
* Selects which instance of the board to configure (for boards that support multiple units).
* Only available for Zorro II/III boards and clockport devices.

### Enable Board
* Enables or disables the selected expansion board in the emulated system.

### Variant
* Selects a specific variant or revision of the board (only shown when the board has variants).

### SCSI ID
* Sets the SCSI device ID (0–7) for boards with a SCSI ID jumper.
* Avoid conflicts with other SCSI devices in the configuration.

### ROM Image
* Selects the ROM image file for the expansion board.
* If multiple ROMs are available for the board type, a dropdown is shown; otherwise a text field is displayed.
* Click `...` to browse for a ROM file (`.rom`, `.bin`). Picking a file also enables the board.

### A4092 Zorro III SCSI

The A4092 is available in builds containing [Amiberry #2871](https://github.com/BlitterStudio/amiberry/pull/2871). Select **A4092 (SCSI.me)** under **SCSI Controllers (AutoConfig)**, enable the board, and select an A4092 ROM image. On macOS, iOS and Android, look under **Hardware → Expansion Boards** instead.

To attach a disk, select the enabled A4092 in the [hardfile’s Controller list](GUI-HDD#controller) and pick a free SCSI ID. Use a bootable RDB hardfile to boot from the controller.

Amiberry does not overwrite the supplied ROM. It stores flash changes beside it, for example in `A4092.rom.0.flash` for the first board. Keep the `.flash` file when moving or backing up the machine if you want to retain the board’s flash contents.

### Disable autoboot
* Prevents the board from booting automatically (only shown for boards with an autoboot jumper).

### PCMCIA card inserted
* Simulates PCMCIA card insertion (only shown for PCMCIA devices such as A600/A1200 PCMCIA cards).

With the A600/A1200 PCMCIA slot enabled and a card configured, [builds containing Amiberry #2871](https://github.com/BlitterStudio/amiberry/pull/2871) can insert or eject the card while emulation is running. On the default Amiga keyboard layout, press **End+F7** to insert and **End+Shift+F7** to eject. The **Insert PCMCIA card** and **Eject PCMCIA card** actions are not in the [Custom controls](https://github.com/BlitterStudio/amiberry/wiki/GUI-Custom) event list. After ejecting, the slot waits until the card has been out for half a second of emulated time before reinserting it.

### 24-bit DMA
* Limits DMA transfers to the 24-bit address space (only shown for boards that support this option).

### Board Settings
* Board-specific jumper and configuration options. These vary by board and may include checkboxes and dropdown selectors.
* **Bus error on master abort** (Prometheus, Prometheus FireStorm and Mediator PCI bridges): a memory or I/O access that no PCI board claims ends with a bus error. With the option off (the default), such reads return all ones and writes are dropped. Configuration space reads of empty slots return all ones either way. Saved as the `masterabort` board setting.

### Active FTP over SLIRP

Active FTP is off by default. If your guest FTP client has no passive mode,
add `amiberry.slirp_ftp_active=true` to the machine’s `.uae` file and restart
emulation. This applies to outbound plain FTP on TCP port 21 through
Amiberry’s built-in SLIRP backend. Passive FTP is unchanged.

## Accelerator Board Settings

### Accelerator Board
* Selects the CPU accelerator board type to emulate.
* Selecting a board automatically sets the appropriate CPU model and adjusts PPC mode if applicable.

### Subtype
* Selects the specific variant or revision of the accelerator board (only shown when the board has subtypes).

### Boot ROM
* Selects the boot ROM image for the accelerator board.
* Only shown when an accelerator board is selected.
* Click `...` to browse for a ROM file.

### Board Memory
* Sets the amount of on-board RAM provided by the accelerator.
* Available sizes depend on the selected board and subtype.
* Only shown when the board supports configurable memory.

### Jumper Settings
* Board-specific jumper configuration options for the accelerator (only shown when the board has jumper settings).

## Miscellaneous Expansions

These options are disabled while emulation is running. If you load a configuration while emulation is running, its `bsdsocket.library`, `uaenet.device` and `uaeserial.device` settings take effect at the next reset of the emulated Amiga, without restarting Amiberry (Amiberry 8.6.0 and later). `uaescsi.device` keeps the setting that emulation started with.

### bsdsocket.library
* Emulates the Amiga `bsdsocket.library` using the host OS network stack, enabling TCP/IP networking in the emulated Amiga.

### uaescsi.device
* Emulates a SCSI device for CD-ROM and hard drive access via the UAE SCSI layer.

### uaenet.device
* Provides direct network device emulation using the host network interface (SANA-II compatible).
