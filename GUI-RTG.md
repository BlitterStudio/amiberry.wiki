# RTG Panel

![RTG](images/panel_rtg.png)

This panel configures the RTG (Retargetable Graphics) card emulation, which provides high-resolution and high-color display modes beyond the native Amiga chipset capabilities. RTG is compatible with Picasso96 and CyberGraphX graphics software.

## RTG Graphics Card

### Board selector
* Selects the RTG graphics card to emulate.
* Select `-` to disable RTG.
* Available boards include UAE software RTG (Zorro II and Zorro III) and emulated hardware cards.
* **ZZ9000 [Zorro II]** — Emulates the MNT ZZ9000 with 4 MB VRAM: RTG modes, pixel formats, panning, palettes, accelerated drawing/blits, hardware sprites and screen split, plus the card's Ethernet, AX audio and SDK services. Equivalent to `gfxcard_type=ZZ9000_Z2`, `gfxcard_size=4`. See [ZZ9000 RTG Card](ZZ9000-RTG-Card) for full details.
* **ZZ9000 [Zorro III]** — The ZZ9000 with 128 MB VRAM, adding the off-screen surface allocator, `WriteYUVRect`, the Picasso96 video-window/PIP, and ZZPlay video playback. Equivalent to `gfxcard_type=ZZ9000_Z3`, `gfxcard_size=128`.

### ZZ9000 Ethernet
* Shown only when a ZZ9000 board is selected.
* Selects the host network backend for the installed `ZZ9000Net.device`: `Disconnected`, SLIRP (the default), or a TAP/pcap adapter when those backends are available.
* While the board is running, the panel also shows whether the host backend is active or disconnected.
* Saved as `zz9000_net` in the configuration file.

### ZZ9000 INT2
* Shown only when a ZZ9000 board is selected.
* Moves the card's Ethernet and audio interrupts from INT6 (the default) to INT2. Match it to the guest's `ZZ9K_INT2` setting, and change it before booting.
* Saved as `zz9000_int2` in the configuration file.

### Monitor
* Assigns this RTG board to a logical Amiga monitor (Monitor 1 through Monitor 4).
* This is preparation for future multi-window support where each monitor would be a separate emulator window.
* Currently all monitors share the same window; this setting is saved for forward compatibility.
* Saved as `gfxboard[N].monitor` in the configuration file.

### Override initial native chipset display
* When enabled, the RTG display is active at startup instead of the native Amiga chipset display.
* Only available when a board with memory is configured.

## VRAM size

* Sets the amount of video memory on the emulated RTG card.
* Available range depends on the selected board:
  * UAE Zorro II: 1MB to 8MB
  * UAE Zorro III / PCI: 1MB to 256MB
  * Hardware boards: limited to the board's hardware minimum and maximum

## Color modes

These options are only available for UAE software RTG boards (not hardware boards).

### 8-bit
* Selects the 8-bit color mode.
* Options: `8-bit` (disabled), `CLUT (*)` (Color LookUp Table, palette-based)

### 15/16-bit
* Selects the 15/16-bit color format.
* Options: `15/16-bit` (disabled), `All`, `R5G6B5PC (*)`, `R5G5B5PC`, `R5G6B5`, `R5G5B5`, `B5G6R5PC`, `B5G5R5PC`
* R=Red, G=Green, B=Blue, PC=PC byte order. The `(*)` marks the default recommended format.

### 24-bit
* Selects the 24-bit true color format.
* Options: `24-bit` (disabled), `All`, `R8G8B8`, `B8G8R8`

### 32-bit
* Selects the 32-bit color format with alpha channel.
* Options: `32-bit` (disabled), `All`, `A8R8G8B8`, `A8B8G8R8`, `R8G8B8A8 (*)`, `B8G8R8A8`
* A=Alpha channel for transparency.

## Display and scaling options

### Scale if smaller than display size
* Automatically scales the RTG output up when the RTG resolution is smaller than the display window.

### Always scale in windowed mode
* Scales the RTG output even when running in a window.

### Always center
* Centers the RTG display on screen without scaling.

### Integer scaling
* Scales the display by whole number multiples only (2x, 3x, etc.) for sharp, pixel-perfect output.
* When combined with **Full-window** mode (borderless desktop fullscreen), integer scaling works without requiring an exact monitor mode switch — the window fills the desktop and scales to the largest whole-number multiple that fits.

### Integer scale limit
* Allows RTG integer scaling to use fractional 1/x steps when an exact whole-number scale does not fit.
* Options: `1/1`, `1/2`, `1/4`, `1/8`
* Only available when "Integer scaling" is enabled.

### Zero Copy (Buffer sharing)
* Shares display buffers directly between the emulation and the renderer for improved performance.
* Only available for UAE software RTG boards.

### Native/RTG autoswitch
* Automatically switches between the native Amiga chipset display and the RTG display as applications change modes.
* With a UAE RTG board, or a hardware board that has its own monitor switch (for example the CyberVision 64), the box is always ticked and cannot be changed. It can be changed only for hardware boards without a monitor switch.

### Multithreaded
* Uses multiple CPU threads for RTG rendering. Improves performance on multi-core systems.
* Only available for UAE software RTG boards.

### Hardware sprite emulation
* Uses the RTG card's hardware sprite engine to render the mouse pointer.
* Only available for UAE software RTG boards.
* Enabled by default, as in WinUAE. RTG software without its own software pointer (for example PrismRTG) needs it to show a mouse pointer.

### Hardware vertical blank interrupt
* Emulates a hardware VBlank interrupt for RTG display timing.
* Only available for UAE software RTG boards.

## Screen Mode settings

### Display
* Selects which physical host display the RTG output appears on. Only shown when two or more displays are connected.
* This is independent of the native display selector in the [Display](GUI-Display) panel.
* When set to a different display than the native output, the emulator window moves between displays as Native/RTG autoswitch toggles between modes.
* Saved as `gfx_display_rtg` in the configuration file.

### Refresh rate
* Sets the RTG display refresh rate.
* Options: `Chipset` (uses native Amiga timing), `Default`, `50`, `60`, `70`, `75` Hz

### Buffer mode
* Sets the number of display buffers used.
* Options:
  * `Double buffering` — Two buffers (standard)
  * `Triple buffering` — Three buffers, reduces screen tearing at the cost of more VRAM

### Aspect ratio
* Controls aspect ratio correction when scaling the RTG display.
* Options:
  * `Disabled` — No aspect ratio correction
  * `Automatic` — Corrects aspect ratio for square pixels
