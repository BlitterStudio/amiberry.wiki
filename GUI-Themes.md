# Themes Panel
![Themes](images/panel_themes.png)

The Themes panel allows you to customize the look of the Amiberry GUI.

## Theme selection

### Theme
* Selects a theme preset from available `.theme` files
* **Default.theme** and **Dark.theme** are built-in presets and cannot be overwritten
* When a built-in preset has unsaved changes, the selector shows `(modified)` after its name and a warning below it says the changes last until the GUI closes unless you use **Save as...**
* Unsaved changes are discarded when the GUI closes. The next time it opens, the panel shows the saved theme

## Font

### Font
* Path to the TTF, OTF, or TTC font file used for the GUI
* Click **...** to browse the filesystem for a font file
* Click **Apply font** to reload and apply the selected font file

### Size
* Adjusts the font size using the **-** and **+** buttons (range: 8–32)

### System fonts
* Expandable list of fonts detected on the host system
* **Search**: Filter the font list by typing a search term. Click **X** to clear the filter
* Click any font in the list to select it as the current GUI font

## Colors

Adjust colors for individual GUI elements. Changes are previewed live in the interface:

### Window
* **Window background**: Main background color for windows and panels
* **Input fields**: Background color for text fields, combos, and input boxes

### Text
* **Text**: Primary text color
* **Text disabled**: Color for disabled or inactive text

### Buttons
* **Button**: Normal button background color
* **Button hover**: Button background color when hovered with the mouse

### Accent
* **Active / accent**: Accent color for active controls, sliders, and checkmarks, and for the selected row in the Configurations, Hard drives/CD and Hardware info lists
* **Selection highlight**: Background color for selected text in text fields

### Borders
* **Border / separator**: Color for panel borders and section separators

### Tables
* **Table header**: Background color for table headers

### Overlay
* **Modal dim**: Dimming color applied to the background when a modal dialog is open

### Status text
* **Warning**: Color for warning messages, such as the floppy drive reset notice
* **Error**: Color for error messages and paths that do not exist
* **Success**: Color for success messages
* Theme files saved before these options existed get status colors worked out from their window and input field colors: each color is darkened or lightened until it stands out clearly from both backgrounds

## Actions

### Use
* Applies the current theme immediately and sets it as the active theme in settings. If changes were made to a custom theme, they are saved to the theme file
* Built-in presets (`Default.theme` and `Dark.theme`) cannot be overwritten. Using a built-in preset with changes opens the **Save as...** dialog with a suggested name, such as `Default custom` (numbered if that name is taken)

### Save
* Overwrites the current custom theme file with the current colors and font settings. Disabled when a built-in preset (`Default.theme` or `Dark.theme`) is selected; its tooltip then points to **Save as...**

### Save as...
* Opens a popup dialog to save the current font and color settings as a new `.theme` file

### Reset
* Reloads the current theme from disk, discarding any unsaved changes
