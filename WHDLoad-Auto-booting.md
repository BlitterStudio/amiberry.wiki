# WHDLoad Auto-booting

The **WHDLoad Booter** allows you to launch WHDLoad-installed games directly from compressed archives without manually setting up AmigaOS or WHDLoad. Amiberry handles the configuration, installation, and startup automatically.

## Requirements

1.  **WHDLoad Booter Files**: Amiberry includes the boot data (`boot-data.zip`) and the game database in its `WHDBoot` folder, which it creates automatically. WHDLoad itself, JST, the Kickstart `.RTB` files and the optional Amiga libraries are not bundled, because their licences don't allow it. Download them from their authors' sites with **Update WHDBooter files** in the [Paths panel](GUI-Paths), or run Amiberry with `--download-whdboot`. The native Android, Apple and Windows apps have the same download under App Settings → WHDLoad.
2.  **Kickstart ROMs**: WHDLoad requires specific kickstart copies to be available. Amiberry relies on standard Kickstarts (3.1, and 1.3 for some games) in your configured ROMs path. See [Kickstart ROMs (BIOS)](Kickstart-ROMs-(BIOS)).
3.  **Game Archives**: RetroPlay `.lha` archives are the recommended standard and the most consistently supported launch format. Some GUI/IPC paths also accept `.lzh` and `.lzx` archives.

## Usage

### Method 1: GUI (Quickstart)
1.  Open the **Quickstart** panel.
2.  Locate the **WHDLoad auto-config** section.
3.  Click the button to select your `.lha` game file.
4.  Amiberry will auto-detect the game settings from its game database (`whdload_db.json`).
5.  Click **Start**.

### Method 2: Command Line
You can launch a game directly from the terminal (useful for frontends like RetroPie/EmulationStation):

```bash
amiberry --autoload "/path/to/game.lha"
```

*Note: You can simply pass the filename without `--autoload` in newer versions:*
```bash
amiberry "/path/to/game.lha"
```

## Game Compatibility & Settings

Amiberry uses a JSON database (`whdload_db.json`) to look up the best settings for each game (Chipset, CPU, Memory).
*   **Update Database**: You can update this database from the **Paths** panel -> **Update WHDBooter files** (or run with `--download-whdboot`).
*   **Contribute Settings**: Settings are maintained at [amiberry-game-db](https://github.com/BlitterStudio/amiberry-game-db). You can submit game settings using the [issue template](https://github.com/BlitterStudio/amiberry-game-db/issues/new?template=game-settings.yml) or read [CONTRIBUTING.md](https://github.com/BlitterStudio/amiberry-game-db/blob/main/CONTRIBUTING.md).

### Customizing Settings
If you need to override the default settings for a specific game:
1.  Load the game via the GUI or command line.
2.  Open the Amiberry GUI (F12).
3.  Go to the **Configurations** panel.
4.  Make your changes (e.g., change controls, CPU speed).
5.  Click **Save**.
    *   This creates a `.uae` file with the same name as the game (e.g., `GameName.uae`).
    *   Next time you load `GameName.lha`, Amiberry will automatically load `GameName.uae` instead of the database defaults.

In Amiberry 8.6.0 and later, loading another WHDLoad game or CD image forgets the configuration that was loaded before. The window title, the name offered when saving a configuration, and the file that **Reload** loads then follow the new game or CD, or its own `.uae` file if it has one. Earlier versions kept the name of the first game once its `.uae` file had loaded.
