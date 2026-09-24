# Disk Swapper Panel

![DiskSwapper](images/panel_diskswapper.png)

The Disk Swapper panel lets you preload up to 20 floppy disk images into numbered slots. During emulation you can swap any of these images into a floppy drive without opening the GUI.

## Disk Swapper List

The panel shows a table with three columns: slot number, disk image filename, and the drive the image is currently mounted in.

### Slot controls (... button)
* Opens a file browser to select a disk image for that slot
* Supported formats: `.adf`, `.adz`, `.dms`, `.ipf`, `.zip`, `.7z`, `.lha`, `.lzh`, `.lzx`, `.fdi`, `.scp`, `.wrp`, `.dsq`, `.gz`, `.xz`, `.hdf`, `.img`
* Selecting an archive containing multiple disk images automatically populates consecutive slots in the list.

### Clear slot (X button)
* Removes the disk image assigned to that slot

### Drive button
* Shows which drive the image is currently inserted in (e.g. `DF0:`, `DF1:`)
* When no image is mounted the button is blank
* Clicking the button swaps that disk image into the corresponding drive and adds it to the recently used list

### Remove All
* Clears all 20 slots and ejects any images that were mounted in drives
