# Kickstart ROMs (BIOS)

Amiberry requires original Amiga Kickstart ROM images to function correctly. While a built-in AROS ROM is provided as a fallback, it has low compatibility.

## Usage
Copy your Kickstart ROM files into the defined **ROMs** path (default: **HOME**`/ROMs/`). Amiberry scans this directory recursively.

> [!IMPORTANT]
> **WHDLoad Auto-Booter Requirements**
> The WHDLoad Booter needs the Kickstart 3.1 (A1200) ROM. Games that use WHDLoad's Kickstart 1.3 emulation also need the Kickstart 1.3 ROM. Amiberry uses these to create the necessary WHDLoad environment.

## Essential ROMs

For maximum compatibility, we recommend the following set. The **WHDLoad** column shows how the auto-booter uses each file.

| Model | Version | Common Filename | CRC32 | WHDLoad |
| :--- | :--- | :--- | :--- | :---: |
| **A1200** | Kickstart v3.1 r40.68 | `kick40068.A1200` | `1483a091` | **Required** |
| **A500** | Kickstart v1.3 r34.5 | `kick34005.A500` | `c4f0f55f` | Needed by games that run on Kickstart 1.3 |
| **A600** | Kickstart v2.05 r37.350 | `kick37350.A600` | `43b0df7b` | Recommended: runs non-AGA games; without it they run on the A1200 setup |
| **A500** | Kickstart v1.2 r33.180 | `kick33180.A500` | `a6ce1636` | Optional |
| **A4000** | Kickstart v3.1 r40.68 | `kick40068.A4000` | `d6bae334` | Optional |
| **CD32** | Kickstart v3.1 r40.60 | `kick40060.CD32` | `1e62d4a5` | Optional |
| **CD32** | Extended-ROM r40.60 | `ext40060.CD32` | `87746be2` | Optional |

## Symlinks
Amiberry will automatically identify these ROMs by their **CRC32 checksum**, regardless of their filename. When using the WHDLoad Booter, it will create symlinks to these files with the names WHDLoad expects (e.g., `kick34005.A500`) inside the `WHDBoot/save-data/Kickstarts` directory. On Windows and Android it copies the files instead. You do **not** need to rename them manually. Besides the ROMs above, the booter links Kickstart 1.0 (`kick31034.A1000`), 2.04 (`kick37175.A500`), 3.0 (`kick39106.A1200`) and 3.1 for the A600 (`kick40063.A600`) when you have them, and `rom.key` for encrypted Amiga Forever ROMs.

WHDLoad's Kickstart emulation also needs a `.RTB` relocation file for each Kickstart. These are not bundled with Amiberry; **Update WHDBooter files** in the [Paths panel](GUI-Paths) or `--download-whdboot` downloads them.

## Where to get them?
*   **Amiga Forever**: The easiest legal way to get all required ROMs. Its ROMs are encrypted: copy Amiga Forever's `rom.key` file into the ROMs folder with them, and Amiberry decrypts them.
    After installing, the ROMs (with the `.rom` extension) and `rom.key` are usually in `C:\users\Public\Documents\Amiga Files\Shared\rom`. For Linux users installing under Wine, this translates to `~/.wine/drive_c/users/Public/Documents/Amiga Files/Shared/rom`
*   **Hyperion Entertainment**: AmigaOS 3.1.4 / 3.2 Kickstarts are also supported.
*   **Dump your own**: You can extract the ROM from your physical Amiga using tools like `transrom`.
