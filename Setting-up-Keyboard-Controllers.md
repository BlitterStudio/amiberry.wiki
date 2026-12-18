From Amiberry 2.5 onwards, support is provided for universal gamepad / controller mapping.

There are two options available for this purpose:

- A standard USB or Bluetooth connected device, automatically detected by the host system
- Remapping of keyboard controls (or a keyboard controller device, such as [Ultimarc's I-PAC devices](https://www.ultimarc.com/ipac.html)) to act as a controller.

To use a regular controller as a joystick device, follow the details on the [Setting up Input Controllers](https://github.com/BlitterStudio/amiberry/wiki/Setting-up-Input-Controllers) page. 


# Selecting a Keyboard Control Device

Under the Amiberry Input panel, select one of the keyboard layouts in any Amiga port's **Device** dropdown.

Built-in layouts are:

- **Keyboard Layout A**: Numpad directions, `0`/`5` = Fire, Decimal/DEL = 2nd Fire
- **Keyboard Layout B**: Cursor keys, Right Ctrl/Right Alt = Fire, Right Shift = 2nd Fire
- **Keyboard Layout C**: WSAD, Left Alt = Fire, Left Shift = 2nd Fire
- **Keyboard Layout D**: Cursor keys, Left Ctrl/Left Alt = Fire, Left Shift = 2nd Fire
- **Keyrah Layout**: Cursor keys, Space/Right Alt = Fire, Right Shift = 2nd Fire
- **RetroArch keyboard as joystick (player 1)** to **(player 4)**: use keyboard bindings from the configured RetroArch `.cfg` file


# Customising the Keyboard Control Device

If you wish to change the layout of buttons used for the Keyboard mapping, you will require a RetroArch.cfg file to be read.

If you are using a pre-packaged system, such as RetroPie, controller mapping, you will have already had a RetroArch configuration set up, and you can skip this section. 

If you require the creation of your own .cfg file, or wish to use a layout specifically for Amiberry, you can create a file for this purpose with a plain text editor.

The below example details the options which are read for this purpose, and the below example can be copied and modified as required.

```
# Keyboard input. Will recognize letters ("a" to "z") and the following special keys (where "kp_"
# is for keypad keys):
#
#   left, right, up, down, enter, kp_enter, tab, insert, del, end, home,
#   rshift, shift, ctrl, alt, space, escape, add, subtract, kp_plus, kp_minus,
#   f1, f2, f3, f4, f5, f6, f7, f8, f9, f10, f11, f12,
#   num0, num1, num2, num3, num4, num5, num6, num7, num8, num9, pageup, pagedown,
#   keypad0, keypad1, keypad2, keypad3, keypad4, keypad5, keypad6, keypad7, keypad8, keypad9,
#   period, capslock, numlock, backspace, multiply, divide, print_screen, scroll_lock,
#   tilde, backquote, pause, quote, comma, minus, slash, semicolon, equals, leftbracket,
#   backslash, rightbracket, kp_period, kp_equals, rctrl, ralt
#
# Keyboard input, Joypad and Joyaxis will all obey the "nul" bind, which disables the bind completely, 
# rather than relying on a default.
input_player1_a = "x"
input_player1_b = "z"
input_player1_y = "a"
input_player1_x = "s"
input_player1_start = "enter"
input_player1_select = "rshift"
input_player1_l = "q"
input_player1_r = "w"
input_player1_left = "left"
input_player1_right = "right"
input_player1_up = "up"
input_player1_down = "down"
# input_player1_l2 =
# input_player1_r2 =
# input_player1_l3 =
# input_player1_r3 =
```

The example sets up player 1. Players 2 to 4 use the same keys with their own prefix (`input_player2_a` and so on), for the **RetroArch keyboard as joystick (player 2)** to **(player 4)** devices.

Amiberry reads `left`, `right`, `up`, `down`, `a`, `b`, `x`, `y`, `l`, `r` and `start`, in that order, and stops at the first one that is missing or names an unknown key. `select` and the `l2`/`r2`/`l3`/`r3` entries are not used. The quit (`input_exit_emulator`) and menu (`input_menu_toggle`) keys are read only with player 1's mapping.


# Setting the RetroArch keyboard input

From the Amiberry GUI you should navigate to the Paths panel. 
From here you will need to select the location where your `retroarch.cfg` file has been stored. 

For RetroPie, you should select `/opt/retropie/configs/all/retroarch/retroarch.cfg`

Once selected, click the 'Rescan Paths' button shown at the bottom of the panel.

