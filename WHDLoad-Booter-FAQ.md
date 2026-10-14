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
*   Ensure you have your Kickstart keys in the `roms/kickstart` directory.
*   Amiberry will automatically symlink recognized ROMs for WHDLoad to use.
*   Check [[Kickstart ROMs (BIOS)]] for naming conventions.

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
Yes. Create a custom `.uae` configuration for the game (see [[WHDLoad Auto-booting]]). Inside the `.uae` file, you can manually add WHDLoad arguments if needed, though usually the Splash Screen options or tooltypes are handled by the game installer itself.
