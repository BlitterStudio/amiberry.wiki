# Configurations Panel

![PanelConfigurations](images/panel_configurations.png)

Manages Amiberry configuration files (`.uae`). A configuration stores all emulation settings — CPU, chipset, memory, drives, and controls — in a single file.

## Configuration List

A scrollable list of all `.uae` files found in the configured configurations directory. Each entry shows the filename and, if present, its description in parentheses. Click an entry to select it; double-click to load it immediately, close the GUI, and start emulation.

### Category Grouping
* When **Read config metadata** is enabled in [Global Settings](GUI-Global-Settings), Amiberry scans category and description metadata from `.uae` files
* When categories are present, the list is organized into collapsible category headers
* Configurations without a category appear under an **Ungrouped** header
* Searching for a category name reveals and expands matching groups
* Expanded groups are remembered across restarts (the `config_group_expanded` entries in [`amiberry.conf`](Amiberry.conf-options)). A group is forgotten when no configuration uses its category any more

## Search

### Search
* Filters the configuration list in real time as you type
* The search is case-insensitive and matches configuration filenames as well as category headers
* The **X** button clears the search field and restores the full list

## Fields

### Name
* Shows the filename (without extension) of the selected configuration
* You can type a new name here before saving to create a new configuration file

### Description
* Shows the description stored inside the selected configuration file
* You can edit this field before saving; the description is written into the `.uae` file

### Category
* Shows the category assigned to the configuration
* Editable when config metadata scanning is enabled (disabled for RP9 packages)
* Used to group configurations under collapsible section headers in the list

## Actions

### Load
* Loads the selected configuration into the emulator
* All current settings are replaced by the values in the file

### Save
* Saves the current emulation settings to a `.uae` file using the name in the Name field
* The file is saved in the configured configurations directory
* If the name matches an existing file it is overwritten; if it is a new name a new file is created
* The description and category are written into the saved file
* Managed Amiberry path entries are rewritten in canonical form, and duplicate or obsolete path entries are removed during save

### Save As...
* Opens a file dialog to save the configuration to any location with any filename
* Useful for saving configurations outside the default configurations directory, or for exporting a configuration to share with others
* The description and category are written into the saved file
* After saving, the configuration list is refreshed and the newly saved file is selected

### Delete
* Deletes the selected configuration file from disk
* A confirmation dialog asks "Do you want to delete '...'?" before the file is removed
