# WHDLoad Workflow

This page provides a quick, reliable setup flow for WHDLoad titles in Amiberry. For deeper details, see [WHDLoad Auto-booting](WHDLoad-Auto-booting), [WHDLoad Booter FAQ](WHDLoad-Booter-FAQ), and [WHDLoad Panel](GUI-WHDLoad).

## 1) Prepare prerequisites

- Kickstart ROMs installed (see [Kickstart ROMs (BIOS)](Kickstart-ROMs-(BIOS))).
- WHDLoad archives (`.lha` recommended; some GUI/IPC paths also accept `.lzh` and `.lzx`) available in your WHDLoad path.
- WHDLoad and its tools downloaded into the `WHDBoot` directory with **Update WHDBooter files** in the [Paths panel](GUI-Paths) (see [WHDLoad Auto-booting](WHDLoad-Auto-booting#requirements)).

## 2) Set your paths

Go to the [Paths panel](GUI-Paths) and set:
- WHDLoad Archives path
- Kickstarts path
- Configurations path (if you want per-title configs)

Click **Rescan Paths** after changes.

## 3) Load a WHDLoad title

Use any of the following:
- [WHDLoad Panel](GUI-WHDLoad)
- Quickstart (WHDLoad Auto-boot section)
- Command line (`amiberry MyGame.lha` or `amiberry --autoload MyGame.lha`)

If recognized, Amiberry will auto-populate fields and apply recommended settings from the WHDLoad game database (`whdload_db.json`).

## 4) Save per-title configuration (optional)

If you want per‑title overrides:
- Load the `.lha` and confirm settings
- Save the configuration under the same base name as the archive
- Amiberry will auto‑use it for future loads

## 5) Common pitfalls

### Title boots to Workbench
- The `.lha` is not recognized in the database.
- The WHDLoad archive is in the wrong folder.
- WHDLoad itself is missing. Download it with **Update WHDBooter files**.

### Missing or incorrect settings
- The database entry is outdated or missing fields.
- You saved a `.uae` config without loading the `.lha` first.

### No input / wrong input
- Check default controller/mouse in [Input](GUI-Input) and [Custom Controls](GUI-Custom).
- Ensure RetroArch mappings (if used) are configured in [Paths](GUI-Paths).

## 6) Advanced options

- Use **Custom Fields** in the [WHDLoad Panel](GUI-WHDLoad) to tweak per‑title options.
- Suggest updates to the database via [amiberry-game-db](https://github.com/BlitterStudio/amiberry-game-db) (see [CONTRIBUTING.md](https://github.com/BlitterStudio/amiberry-game-db/blob/main/CONTRIBUTING.md)). For database structure details, see [WHDLoad DB Structure](Structure-of-the-whdload_db.json-file) (or the [legacy XML format](Structure-of-the-whdload_db.xml-file)).
