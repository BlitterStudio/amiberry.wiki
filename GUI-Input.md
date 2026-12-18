# Input Panel

![PanelInput](images/panel_input.png)

This panel configures input devices for the Amiga's joystick ports, the emulated parallel port adapter, game controller settings, and mouse behavior.

## Mouse and Joystick settings

### Port 1 / Port 2
* Each port row configures one of the two main Amiga joystick ports (Port 1 is typically used for the mouse, Port 2 for the joystick)

#### Device
* Selects the host input device assigned to this port
* **None**: No device assigned
* **Keyboard Layout A**: Numpad directions, 0/5 = Fire, Decimal/DEL = 2nd Fire
* **Keyboard Layout B**: Cursor keys, RCtrl/RAlt = Fire, RShift = 2nd Fire
* **Keyboard Layout C**: WSAD keys, LAlt = Fire, LShift = 2nd Fire
* **Keyboard Layout D**: Cursor keys, LCtrl/LAlt = Fire, LShift = 2nd Fire
* **Keyrah Layout**: Cursor keys, Space/RAlt = Fire, RShift = 2nd Fire
* **RetroArch keyboard as joystick (player 1)** to **(player 4)**: Use the keyboard as a joystick, with the keys that player's `input_playerN_*` entries set in the RetroArch `.cfg` file (see [Setting up Keyboard Controllers](https://github.com/BlitterStudio/amiberry/wiki/Setting-up-Keyboard-Controllers))
* Physical joystick and mouse devices detected by the system are listed after the keyboard layouts

#### Autofire
* Controls automatic fire button repetition for this port
* **No autofire (normal)**: Fire button works normally
* **Autofire**: Fire button repeats automatically while held
* **Autofire (toggle)**: Press fire once to start autofire, press again to stop
* **Autofire (always)**: Fire is always active regardless of button state
* **No autofire (toggle)**: Toggle between normal and no-fire states

#### Mode
* Sets the emulation mode for the device on this port
* **Default**: Automatic mode based on device type
* **Wheel Mouse**: Mouse with scroll wheel support
* **Mouse**: Standard mouse
* **Joystick**: Digital joystick
* **Gamepad**: Gamepad with multiple buttons
* **Analog Joystick**: Analog joystick with axis support
* **CDTV remote mouse**: CDTV infrared remote as mouse
* **CD32 pad**: Sega-style CD32 gamepad with shoulder buttons

#### Remap / Test
* Opens the controller mapping dialog for the selected joystick device. Only available when a physical joystick is assigned

#### Mouse map
* Maps mouse movement to an analog stick input
* **None**: No mouse mapping
* **LStick**: Map mouse movement to the left analog stick
* Only available when Mode is not set to Default

### Swap ports
* Swaps the devices assigned between Port 1 and Port 2

### Mouse/Joystick autoswitching
* Automatically switch Port 1 and Port 2 device assignments based on which device is being actively used

### Multi-mouse support
* Default: **off**. All mouse input (whether from a trackpad, USB mouse, Bluetooth mouse, etc.) is merged into a single logical "System mouse" device. This is the most reliable option and works identically on all platforms
* When **enabled**, each physical mouse SDL detects is listed as a separate device, so you can assign a different mouse to each Amiga port. Intended for 2-player mouse games (e.g., Lemmings)
* On X11/XWayland, virtual aggregator devices (such as "Virtual core pointer" and XTEST slaves) are filtered out automatically. If no real mice remain after filtering, the setting falls back to the single System mouse entry
* Toggling the checkbox re-enumerates mouse devices immediately; port assignments are preserved by index where possible (ports whose bound device no longer exists are reset to `<none>`)

### Map left face button (Xbox X / PS Square) as extra Joy Up
* Binds the left face button (Xbox X / PlayStation Square) as a duplicate of Joystick Up on Joystick and Default port modes, providing a dedicated jump button on modern gamepads
* In Default mode, this overrides the rarely-used 3rd fire button
* Does not apply to CD32 or Gamepad modes

## Emulated parallel port joystick adapter

Configures devices for the Amiga's parallel port joystick adapter, which provides two additional joystick ports (Port 3 and Port 4).

### Port 3 / Port 4
* Each row configures one parallel port joystick

#### Device
* Selects the host input device for this parallel port. Same device list as the main ports above

#### Autofire
* Same autofire options as the main ports above

#### Remap / Test
* Opens the controller mapping dialog. Only available when a physical joystick is assigned

## Game Controller Settings

### Joystick dead zone
* Sets the analog stick dead zone as a percentage (0–100%). The dead zone is the area around the center position that produces no input response, preventing drift from imprecise sticks

### Autofire Rate
* Sets the speed of autofire button repetition
* **Off**: Autofire disabled
* **Slow**: Slow repeat rate
* **Medium**: Medium repeat rate
* **Fast**: Fast repeat rate

### Digital joy-mouse speed
* Sets the mouse cursor speed when controlled by digital joystick directions. The current value is shown next to the slider

### Analog joy-mouse speed
* Sets the sensitivity multiplier for mouse cursor movement when controlled by an analog joystick. The current value is shown next to the slider

## Mouse extra settings

### Mouse speed
* Mouse sensitivity multiplier. 100 = normal speed; higher values increase cursor speed

### Mouse untrap
* Defines how to release the mouse cursor from the emulator window
* **None**: Mouse cannot be untrapped by a button
* **Middle button**: Press the middle mouse button to release the mouse
* **Magic mouse**: Use the magic mouse method to release
* **Both**: Either middle button or magic mouse method

### Install virtual mouse driver
* Installs a virtual mouse driver for tablet or touchscreen absolute positioning support

### Magic Mouse cursor
* Controls which cursor is shown when using the virtual mouse driver
* **Both**: Show both the Amiga cursor and the host cursor
* **Native only**: Show only the Amiga cursor
* **Host only**: Show only the host cursor
* Only available when the virtual mouse driver is installed

### Tablet.library emulation
* Emulates the Amiga tablet.library for graphics tablet support. Only available when the virtual mouse driver is installed

### Tablet mode
* Sets the tablet input mode. Only available when the virtual mouse driver is installed
* **Disabled**: Tablet mode off
* **MouseHack**: Absolute mouse positioning using the MouseHack method
* **Real Tablet**: Full pressure-sensitive pen and tablet input via SDL3

## Controller hotplug

Controllers connected or disconnected while emulation is running are automatically detected without requiring a restart. Amiberry monitors SDL hotplug events and updates port assignments dynamically.

A saved `.uae` configuration can select the fallback used when an assigned controller is disconnected:

```ini
joyportdefault0=kbd2
joyportdefault1=none
```

The suffix identifies the emulated port: `0` and `1` are the two main joystick ports, while `2` and `3` are the parallel-port adapter ports. Use `none` for no fallback, or `kbd1` through `kbd9` for a keyboard-as-joystick layout:

| Value | Fallback layout |
| --- | --- |
| `kbd1` | Keyboard Layout A |
| `kbd2` | Keyboard Layout B |
| `kbd3` | Keyboard Layout C |
| `kbd4` | Keyrah Layout |
| `kbd5`–`kbd8` | RetroArch keyboard-as-joystick Players 1–4 |
| `kbd9` | Keyboard Layout D |

Invalid values clear the explicit override and return to automatic fallback behavior. The same automatic behavior is used when no `joyportdefaultN` value is saved.
