# Display Panel

![PanelDisplay](images/panel_display.png)

This panel configures how the emulated Amiga screen is rendered on your host display, including window mode, resolution, refresh rate, and color adjustments.

## Display Selection

### Display
* Selects which physical host display the native chipset output appears on. Only shown when two or more displays are connected.
* The emulator window will be centered on the selected display when starting or switching modes.
* This setting is independent of the RTG display selector in the [RTG Board](GUI-RTG) panel — you can assign native and RTG output to different physical displays.
* When Native/RTG autoswitch is enabled, the window automatically moves between the native and RTG displays as modes change.
* Saved as `gfx_display` in the configuration file.

## Screen Settings

### Windowed Size
* Sets the width and height of the emulator window in pixels when running in windowed mode
* **Window resize**: Allow resizing the emulator window by dragging the window edges
* **Borderless**: Remove window decorations (title bar and borders) while in windowed mode. Only available when Native mode is set to Windowed

### Native
* Controls the display mode for the native Amiga chipset output
* **Windowed**: Runs in a resizable window
* **Full-window**: Borderless fullscreen using the current desktop resolution (recommended)

### Native VSync
* Controls vertical sync for the native chipset display
* **-**: VSync disabled (software frame pacing)
* **Standard**: Waits for vertical blank before presenting the frame
* **Standard 50/60Hz**: Standard VSync with enforced 50 or 60 Hz refresh rate
* **Adaptive**: Uses VRR (FreeSync/G-SYNC) with late-swap tearing fallback on supported displays

**Note on Standard VSync pacing**: When the host monitor refresh rate matches the Amiga target (`vblank_hz`) within ~1 Hz — for example a 50 Hz monitor + PAL game, or a 60 Hz monitor + NTSC game — Amiberry paces the emulator directly off the GPU's vblank (hardware pacing) for smooth scrolling. When the rates don't match (e.g. 60 Hz monitor + 50 Hz PAL game), Amiberry falls back to software timing so audio and emulation stay in sync. The decision is automatic, re-checked when display modes or windows change, and Adaptive/VRR always uses software timing.

**Warp mode and VSync**: While warp mode is on, the OpenGL renderer turns VSync off for both native and RTG output, so warp is not limited by the display refresh rate. The selected VSync mode returns when warp ends. Under KMSDRM with SDL 3.4 or later the swap interval stays at 1, so warp there still presents at most one frame per display refresh.

**KMSDRM / DRM-KMS mode**: On Linux with direct display server access (no X11/Wayland), Amiberry can use KMSDRM to drive the display directly. This mode supports hardware VSync pacing at native refresh rates and is useful for embedded/headless setups. Improved stability and mode-switching reliability were added in recent builds.

### RTG
* Controls the display mode for RTG (Picasso96 graphics card) output. Only available when an RTG board is configured
* **Windowed**, **Full-window**: Same options as Native above

### RTG VSync
* Controls vertical sync for the RTG display
* **-**: VSync disabled
* **Standard**: Waits for vertical blank before presenting the frame (software-paced)

### Blacker than black
* Enable proper black levels for displays that support it

### Remove interlace artifacts
* Apply scanline doubling to reduce flickering from interlaced video modes

### Monochrome video out
* Render the display in grayscale, simulating a monochrome monitor

### Filtered low resolution
* Apply filtering to low resolution modes for a smoother appearance

### VGA mode res. autoswitch
* Automatically switch to VGA resolution when VGA modes are detected. Requires HighRes resolution and Double line mode to be active

### Display resync blanking
* Blank the screen briefly when the display mode changes to prevent visual artifacts during mode switches

### Resolution

* Sets the internal rendering pipeline's pixel mapping relative to the
  Amiga's video output. This controls how the emulator's renderer processes
  pixels at each Amiga resolution — it does **not** change the host display
  resolution or the Amiga's screen mode. Disabled when Resolution
  autoswitch is active.
* **LowRes**: Every rendered pixel equals 1 Amiga lores pixel. If the
  Amiga displays hires content, it gets half-resolution rendering.
  Primarily a legacy performance optimization from very early UAE versions.
* **HighRes (normal)**: Lores pixels are rendered as 2 hires pixels
  internally; hires pixels map 1:1. Provides full-quality output for both
  lores and hires Amiga screens. **Recommended for all modern systems.**
* **SuperHighRes**: Rarely needed. Most useful for doubled-scanned AGA
  modes where total horizontal pixels ≈ hires anyway. Not recommended
  as a default.

### Overscan
* Controls how much of the display border area is shown
* **TV Narrow** through **Ultra CSync**: Progressively wider visible areas, from a narrow TV crop up to extreme overscan including composite sync borders

### Resolution autoswitch

* Automatically matches the internal render resolution to the Amiga's
  current screen mode each frame.
* **Disabled**: Uses the fixed resolution from the dropdown above.
* **Always On**: Immediately follows whichever resolution appears in
  the frame.
* **10% / 33% / 66%**: Only switches when the dominant resolution
  covers at least that percentage of the frame. Lower thresholds
  switch more readily.

**Caveats:**
* Mode switches take one frame to take effect, which appears as a
  brief visual glitch on resolution changes.
* Screenshots are captured at whichever resolution was active at that
  moment, so autoswitch may produce inconsistently-sized screenshots.
* AGA chipset modes can emit "hires" pixels even when the overall
  screen is lores, which may trigger unexpected resolution switching.
* Some shaders and post-processing effects depend on a fixed
  resolution and may behave differently when autoswitch changes it
  mid-session.

### Standard
* **PAL**: 50 Hz, used in Europe and most of the world
* **NTSC**: 60 Hz, used in North America and Japan

### FPS adj.
* Runs the selected standard at a custom refresh rate instead of 50 Hz (PAL) or 60 Hz (NTSC). This changes the emulation speed, so a game set to 25 Hz runs at half speed
* Enable the checkbox to use it, then set the rate with the slider (1–99 Hz) or type it into the box. A typed rate below 1 Hz or above 300 Hz is reset to the standard rate
* Unticking the checkbox restores 50 Hz (PAL) or 60 Hz (NTSC)
* PAL and NTSC keep separate rates. A locked rate is saved as `displaydata_pal` or `displaydata_ntsc` in the configuration file, for example `displaydata_pal=25.000000,locked,pal`

**Frame skip**: Amiberry no longer has a frame skip control. Since the WinUAE 6 based core, the frame skip setting (`gfx_framerate`) no longer reduces the number of frames drawn or shown, and WinUAE behaves the same way.

### Display attribute selector
* Select which color attribute to adjust using the slider and numeric input below
* **Brightness**: Overall luminance adjustment
* **Contrast**: Difference between light and dark areas
* **Gamma**: Gamma curve adjustment
* **Gamma [R] / [G] / [B]**: Per-channel gamma correction for red, green, and blue
* **Dark palette fix**: Corrects very dark palette entries (0–3 range)

## Centering

### Horizontal
* Automatically center the display horizontally on screen. Only available when Overscan is set to Overscan or lower and Auto Crop is off (see [Filter](GUI-Filter))

### Vertical
* The checkbox enables Smart centering: it centers the Amiga picture vertically when it fits. Simple centering, available through `gfx_center_vertical=simple`, aligns the picture to the top
* Vertical centering applies to native Amiga modes at Overscan or lower, with Auto Crop off. It has no effect with a video port adapter or CD32 FMV configured
* In Amiberry 8.6.0 the checkbox can change without moving the picture. [PR #2913](https://github.com/BlitterStudio/amiberry/pull/2913) restores vertical centering. The [manual V. Offset](GUI-Filter#v-offset) is a separate control and works in 8.6.0

## Aspect and scaling

### Correct aspect ratio
* Applies Amiga pixel aspect correction to native display modes. It is unavailable when Stretch is selected
* Turning correction off does not switch to Stretch. Auto may still leave black borders if the picture and window have different proportions

### Always stretch PAL as NTSC
* Shows PAL modes with NTSC vertical proportions. The emulated PAL frame is shortened to NTSC height (576 to 486 lines in double line mode), so the bottom part of the PAL display is cut off
* With Correct aspect ratio enabled, the shorter frame is stretched to 4:3, which gives PAL games the taller look of an NTSC display. With it disabled, the picture is only cut
* Applies to standard PAL modes only, not to programmed (VARBEAMEN) display modes
* Experimental: the result is not identical to real NTSC because the vertical blanking line counts differ, and vertical positioning may need adjusting
* Config file option: `gfx_ntscpixelspal` (default `false`)

### Scaling method
* Controls how the display is scaled to fit the window:
  * **Auto**: Uses pixel-perfect integer scaling when it fills the same area as best fit, otherwise smooth scaling
  * **Nearest**: Sharp pixel scaling with no interpolation
  * **Linear**: Smooth scaling using linear interpolation
  * **Integer**: Always uses pixel-perfect integer scaling; may leave black borders
  * **Stretch**: Fills the whole window, ignoring the aspect ratio. It can change the picture's proportions in both PAL and NTSC

## Line Mode

Controls how Amiga scanlines are rendered vertically. Disabled when Resolution autoswitch is active.

### Single
* Display one line per scanline (200 lines for NTSC, 256 for PAL)

### Double
* Display each line twice for better visibility (400 or 512 lines)

### Scanlines
* Simulate CRT scanlines by inserting black lines between display lines

### Double, fields
* Interlaced field rendering: alternates between even and odd lines each frame

### Double, fields+
* Enhanced interlaced field rendering with improved blending between fields

## Interlaced line mode

Controls rendering for interlaced screen modes. Options depend on the current Line Mode selection.

### Single
* Single line mode for interlaced screens. Only available when Line Mode is set to Single

### Double, frames
* Double frames mode for interlaced screens. Only available when Line Mode is set to Double

### Double, fields
* Interlaced field rendering for double line mode

### Double, fields+
* Enhanced interlaced field rendering with improved blending for double line mode
