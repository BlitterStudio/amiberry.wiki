# Custom Events

Custom events let you map specific Amiga inputs (joysticks, mice, or keys) to controller buttons via the GUI.

## Where to configure

Use the [Custom Controls](GUI-Custom) panel to bind a controller button to one of the events below.

## Common uses

- Map Joy2 directions/buttons to a spare controller for two-player games.
- Map mouse buttons/directions to a controller for mouse-driven titles.
- Trigger keyboard keys (e.g., function keys or ESC) from a controller.
- Run emulator actions (quick save state, pause, reset, Disk Swapper) from a controller button.

## Available events

### General
- `None`

### Joystick 2
- `Joy2 Up`
- `Joy2 Down`
- `Joy2 Left`
- `Joy2 Right`
- `Joy2 Horizontal`
- `Joy2 Vertical`
- `Joy2 Horizontal (Analog)`
- `Joy2 Vertical (Analog)`
- `Joy2 Autofire/Mouse2 Left Button`
- `Joy2 Fire/Mouse2 Left Button`
- `Joy2 2nd Button/Mouse2 Right Button`
- `Joy2 3rd Button/Mouse2 Middle Button`
- `Joy2 CD32 Red`
- `Joy2 CD32 Blue`
- `Joy2 CD32 Green`
- `Joy2 CD32 Yellow`
- `Joy2 CD32 RWD`
- `Joy2 CD32 FFW`
- `Joy2 CD32 Play`

### Mouse 2
- `Mouse2 Up`
- `Mouse2 Down`
- `Mouse2 Left`
- `Mouse2 Right`
- `Mouse2 Horizontal`
- `Mouse2 Vertical`

### Joystick 1
- `Joy1 Up`
- `Joy1 Down`
- `Joy1 Left`
- `Joy1 Right`
- `Joy1 Horizontal`
- `Joy1 Vertical`
- `Joy1 Horizontal (Analog)`
- `Joy1 Vertical (Analog)`
- `Joy1 Autofire/Mouse1 Left Button`
- `Joy1 Fire/Mouse1 Left Button`
- `Joy1 2nd Button/Mouse1 Right Button`
- `Joy1 3rd Button/Mouse1 Middle Button`
- `Joy1 CD32 Red`
- `Joy1 CD32 Blue`
- `Joy1 CD32 Green`
- `Joy1 CD32 Yellow`
- `Joy1 CD32 RWD`
- `Joy1 CD32 FFW`
- `Joy1 CD32 Play`

### Mouse 1
- `Mouse1 Up`
- `Mouse1 Down`
- `Mouse1 Left`
- `Mouse1 Right`
- `Mouse1 Horizontal`
- `Mouse1 Vertical`

### Parallel port joysticks
- `Parallel Joy1 Up`
- `Parallel Joy1 Down`
- `Parallel Joy1 Left`
- `Parallel Joy1 Right`
- `Parallel Joy1 Horizontal`
- `Parallel Joy1 Vertical`
- `Parallel Joy1 Autofire Button`
- `Parallel Joy1 Fire Button`
- `Parallel Joy1 Spare/2nd Button`
- `Parallel Joy2 Up`
- `Parallel Joy2 Down`
- `Parallel Joy2 Left`
- `Parallel Joy2 Right`
- `Parallel Joy2 Horizontal`
- `Parallel Joy2 Vertical`
- `Parallel Joy2 Autofire Button`
- `Parallel Joy2 Fire Button`
- `Parallel Joy2 Spare/2nd Button`

### Qualifier and keys
- `Qualifier Special (END)`
- `F1` to `F10`
- `ESC`
- `Tab`
- `CTRL`
- `Caps Lock`
- `Left Shift`
- `Left Alt`
- `Left Amiga`
- `Right Amiga`
- `Right Alt`
- `Right Shift`
- `Cursor Up`
- `Cursor Down`
- `Cursor Left`
- `Cursor Right`
- `Space`
- `Help`
- `Del`
- `Backspace`
- `Return`
- `A` to `Z`
- `Numpad Enter`
- `Numpad 0` to `Numpad 9`
- `Numpad Period`
- `Numpad Plus`
- `Numpad Minus`
- `Numpad Multiply`
- `Numpad Divide`
- `Numpad Left Parenthesis`
- `Numpad Right Parenthesis`
- `Back Quote`
- `1` to `9`, `0`
- `Minus`
- `Equals`
- `Backslash`
- `Left Bracket`
- `Right Bracket`
- `Semicolon`
- `Single Quote`
- `Comma`
- `Period`
- `Slash`

### Mouse wheel
- `Mouse Wheel Down`
- `Mouse Wheel Up`

### Emulator and machine (special events)
These trigger emulator actions instead of Amiga input.

- `Enter GUI`
- `Quit emulator`
- `Shutdown System`: quits Amiberry and powers off the host with `sudo poweroff`, which needs passwordless sudo. It is not offered on macOS and iOS. A configuration that names it there falls back to the control's default
- `Pause emulation`
- `Reset emulation`
- `Hard reset emulation`
- `Activate Cartridge`
- `Quick save state`
- `Quick restore state`
- `Save state`
- `Restore state`
- `Screenshot (file)`
- `Paste from host clipboard`: types the text on the host clipboard into the Amiga as key presses. Amiberry 8.6.0 and later use the keymap AmigaOS has made the default (for example with SetMap), so characters such as `:`, `/` and accented letters come out right on non-US layouts. Until AmigaOS reports a keymap after a reset, the US layout is used. Typographic quotes and dashes are typed as their ASCII forms. Other characters outside ISO-8859-1, and characters the keymap cannot type, are skipped
- `Warp mode`
- `Toggle JIT`
- `Toggle JIT FPU`
- `Auto Crop`
- `On-screen keyboard`
- `Toggle window/full-window`
- `Toggle between mouse grabbed and un-grabbed`
- `Decrease emulation speed`
- `Increase emulation speed`
- `Decrease master volume level`
- `Increase master volume level`
- `Mute/unmute master volume`
- `Swap joystick ports`
- `Mouse Toggle P0 (First Axis)`
- `Mouse Toggle P0 (Second Axis)`
- `Mouse Toggle P1 (First Axis)`
- `Mouse Toggle P1 (Second Axis)`
- `Mouse Speed Down`
- `Mouse Speed Up`

### Disk Swapper
- `Next slot in Disk Swapper`
- `Previous slot in Disk Swapper`
- `Insert disk in current Disk Swapper slot in DF0:`
- `Insert disk in current Disk Swapper slot in DF1:`
- `Insert disk in current Disk Swapper slot in DF2:`
- `Insert disk in current Disk Swapper slot in DF3:`
- `Insert next Disk Swapper slot in DF0:`
- `Insert previous Disk Swapper slot in DF0:`
