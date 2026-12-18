# WHDLoad Booter FAQ

## General Questions

### What is WHDLoad?
WHDLoad is a package that allows Amiga games (originally designed for floppy disks) to run from a hard drive. It fixes compatibility issues, removes disk swapping, and shortens load times.

### What is the WHDLoad Booter?
The Amiberry WHDLoad Booter is a feature that allows you to launch WHDLoad game archives (`.lha`) directly. Amiberry transparently creates a temporary "Hard Drive" environment, installs the game, and launches it, so you don't need to set up a Workbench environment yourself.

### Which game packages are supported?
The booter is optimized for **"RetroPlay" LHA packs**. These use a standard structure (one folder inside the archive containing the `.slave` file). While other packages might work, RetroPlay packs are the supported standard.

## Troubleshooting

### "No slave file found" or "Archive contains multiple folders"
Ensure you are using a proper LHA archive (like RetroPlay's). The archive must contain exactly one top-level folder, which holds the game data and `.slave` file. ZIP files are supported for legacy reasons but LHA is recommended.

### "Kickstart not found" errors
WHDLoad games often require specific Kickstart ROM images (e.g., Kickstart 1.3 or 3.1) to be available to WHDLoad itself.
*   Put your Kickstart ROMs (and `rom.key` for Amiga Forever ROMs) in the **ROMs** folder set in the [Paths panel](GUI-Paths).
*   Amiberry links the recognized ROMs into `WHDBoot/save-data/Kickstarts` under the names WHDLoad expects. On Windows and Android it copies them instead.
*   WHDLoad's Kickstart emulation also needs the `.RTB` files. They are not bundled: download them with **Update WHDBooter files** in the Paths panel (or `--download-whdboot`).
*   Check [[Kickstart ROMs (BIOS)]] for the ROMs the booter uses.

### "WHDLoad is not installed"
WHDLoad, JST and the optional Amiga libraries (XPK, MMULib, explode, medplayer) are not bundled with Amiberry, because their licences do not allow it. Download them from their authors' sites with **Update WHDBooter files** in the Paths panel, `--download-whdboot` on the command line, or App Settings → WHDLoad in the native Android, Apple and Windows apps.

### My controller isn't working / I want to use a mouse
By default, the Amiberry game database (`whdload_db.json`) assigns controllers based on the game type (Joystick for platformers, Mouse for Lemmings).
*   **Override**: Open the GUI (F12) -> **Input** panel. Change Port 1 to the desired device (Mouse/Joystick).
*   **Save Default**: Save a game-specific configuration (see [[WHDLoad Auto-booting]]) to persist this change.

## Advanced

### Updating the Game Database
Amiberry uses `whdload_db.json` to know which settings to use for each game.
*   Go to the **Paths** panel and click **Update WHDBooter files** (or run Amiberry with `--download-whdboot`) to download the latest game database and WHDLoad boot files.
*   The community maintains the database here: [Amiberry Game Database](https://github.com/BlitterStudio/amiberry-game-db). You can submit setting suggestions via the [issue template](https://github.com/BlitterStudio/amiberry-game-db/issues/new?template=game-settings.yml) or read [CONTRIBUTING.md](https://github.com/BlitterStudio/amiberry-game-db/blob/main/CONTRIBUTING.md) to open a pull request.

### Can I pass custom WHDLoad options (e.g., Trainers)?
Yes. In the **WHDLoad** panel, **Custom Fields** sets the options the slave declares, and **Custom** sets WHDLoad's `CUSTOM` text. Save a game-specific configuration (see [[WHDLoad Auto-booting]]) to keep them; it stores them as `whdload_custom1` to `whdload_custom5` and `whdload_custom`.

### A game quits with a memory or stack limit error
Some slaves need their expansion memory in Chip RAM, which WHDLoad's `EXPCHIP` option requests. In Amiberry versions after 8.5.0, the booter adds it when the game database asks for it (`exp_chip`). For a game the database doesn't cover yet, tick **ExpChip** in the [WHDLoad panel](GUI-WHDLoad) and save a game-specific configuration.

### Does the booter use the tooltypes of the game's icon?
In Amiberry versions after 8.5.0, it reads `CUSTOM1` to `CUSTOM5` and `CUSTOM` from the game's icon in the archive; other tooltypes are not used. Some slaves depend on them. Battle Isle, for example, chooses between the intro, the game and the data disks by `CUSTOM1`, and without it WHDLoad stops with "The data/disk-files are damaged or it is an unsupported version".

The game's icon is the one that starts the selected slave and is named after the game's folder, or after its first part (`BattleIsle` in `BattleIsle&DataDisks`). If no icon matches that way and the icons that start the slave disagree, none is used. A saved game-specific configuration takes priority over the icon.

In Amiberry 8.5.0 and earlier, add the value to the game's `.uae` file instead, for example `whdload_custom1=3` for Battle Isle.
