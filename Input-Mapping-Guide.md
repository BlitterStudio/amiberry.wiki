# Input Mapping Guide

This guide consolidates controller and keyboard mapping workflows. For detailed pages, see [Setting up Input Controllers](Setting-up-Input-Controllers) and [Setting up Keyboard Controllers](Setting-up-Keyboard-Controllers).

## Choose your mapping method

### 1) Native Amiberry mappings

Best if you want per‑game controls or quick edits from the GUI.

Steps:
1. Open the [Input panel](GUI-Input) and select devices per port.
2. Use [Custom Controls](GUI-Custom) to bind actions and [Custom Events](Custom-Events) for Amiga inputs.

### 2) RetroArch mappings

Best if you already have RetroArch controller `.cfg` files.

Steps:
1. Set the RetroArch `.cfg` path in [Paths](GUI-Paths).
2. Re‑scan paths.
3. Configure HotKey functions in [RetroArch Commands](RetroArch-Commands).

## Keyboard as joystick

If using keyboard for joystick input:
- Select a keyboard layout, or **RetroArch keyboard as joystick**, as a port's device in the [Input panel](GUI-Input).
- Customize mappings in a RetroArch `.cfg` if needed (see [Setting up Keyboard Controllers](Setting-up-Keyboard-Controllers)).

## Mouse / joystick autoswitching

If you use mouse and joystick together, enable **Mouse/Joystick autoswitching** in the [Input panel](GUI-Input).
See [Mouse/Joystick Autoswitching](Mouse-Joystick-autoswitch-option) for behavior details.

## Multi-mouse (2-player mouse games)

Amiberry merges all host mouse input into a single logical "System mouse" by default, which is the most reliable option on every platform.

To assign a separate physical mouse to each Amiga port (for 2-player mouse games such as Lemmings):

1. Open the [Input panel](GUI-Input).
2. Tick **Multi-mouse support** (next to *Mouse/Joystick autoswitching*).
3. The Port 1 / Port 2 device dropdowns will now list each detected physical mouse. Pick a different mouse per port.

Virtual X11/Wayland aggregator devices (e.g., *Virtual core pointer*, *XTEST pointer*) are filtered automatically. If no real mice are detected after filtering, the setting falls back silently to the single System mouse — check the Amiberry log for a message like `multi-mouse enabled but all N detected devices look virtual` if this happens.

## Common tips

- Use **Rescan Paths** after changing controller configs or moving files.
- Save a per‑game `.uae` config if you need unique mappings for a title.
- If mappings do not apply, confirm the correct device is selected per port.

## Troubleshooting

If a controller isn’t detected or mappings don’t apply, see [Troubleshooting](Troubleshooting).
