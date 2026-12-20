# Filter Panel

![PanelFilter](images/panel_filter.png)

This panel controls cropping, CRT shaders, and bezel overlays applied to the emulated screen output.

## Crop and Offset

### Auto Crop
* Automatically crop black borders from the display. Mutually exclusive with Manual Crop
* The crop starts from the display window the Amiga program sets up and can trim columns that show no picture data. It can keep black pixels inside the game's picture area. If one side still has a larger border, try Manual Crop
* Content in the border outside the display window, such as raster effects or a scroller, widens the crop only after it has been seen for 25 frames. A side shrinks back after 75 frames with no content past the display window on that side. Short flashes therefore do not resize the picture, and border content that comes and goes does not make the crop change size
* A patch of content outside the display window counts only when it covers at least 16 pixels, measured in low-resolution single-line pixels whatever the screen mode. A short colour change on one scanline of the border (a copper split) therefore does not widen the crop

### Manual Crop
* Manually set the visible display area size. When enabled, two sliders set the crop width and height, up to the full frame at the current resolution and line mode (754 x 576 for hires with doubled lines). Mutually exclusive with Auto Crop

### H. Offset
* Moves the crop window across the frame, in pixels at the current resolution. Positive values move the picture left, negative values move it right. Any part of the window that falls outside the frame shows black

### V. Offset
* Moves the crop window up or down the frame, in lines at the current line mode. Positive values move the picture up, negative values move it down. Any part of the window that falls outside the frame shows black

The offsets select pixels from the Amiga frame. They do not turn off the [Display panel's centering controls](GUI-Display#centering) or change how the crop fits into the window. To remove the outer borders from aspect-preserving scaling, use [Stretch](GUI-Display#scaling-method) if you do not mind changing the picture's proportions.

## Native Display Shader

### Shader for native Amiga modes
* Selects the CRT shader applied to native Amiga chipset display modes
* **none**: No shader, raw output
* **tv**: Built-in CRT television shader
* **pc**: Built-in PC monitor shader
* **lite**: Lightweight CRT shader
* **1084**: Commodore 1084 monitor shader
* Additional `.glsl` and `.glslp` preset files from the Shaders directory are listed after the built-in options

### Shader Parameters...
* Opens a popup window to adjust parameters for the currently selected native shader (available when OpenGL is enabled)
* If the shader declares adjustable parameters, sliders are provided to tune each value, along with:
  * **Reset to Shader Defaults**: Restores all parameters to the default values declared by the shader
  * **Save Parameters**: Saves the adjusted values as defaults for the native shader
* **Parameter persistence**: Values saved with **Save Parameters** are kept per-shader, per-display-type (native chipset vs RTG) and persist across sessions. Changing shaders or switching between native/RTG modes preserves each shader's last-used parameter set independently. Saved as `shader_parameter` entries in `amiberry.conf`.

## RTG Display Shader

### Shader for RTG/Picasso modes
* Selects the CRT shader applied to RTG/Picasso96 graphics card display modes
* Same shader options as the Native Display Shader above

### Shader Parameters...
* Opens the shader parameters popup for the currently selected RTG shader

## Bezel Overlay

### Built-in CRT bezel
* Enables the built-in CRT television bezel frame overlay. Only works with the built-in CRT shaders (tv, pc, 1084). Disabled when a custom bezel is selected

### Custom bezel overlay
* Selects a custom bezel image (PNG with transparency) from the Bezels directory. Works with all shader types. Selecting any option other than "none" automatically disables the built-in CRT bezel. Set to "none" to disable

## Buttons

### Rescan Shaders & Bezels
* Rescans the Shaders and Bezels directories to pick up any newly added files

### Save Defaults
* Saves the current shader selections and bezel settings as application defaults
