Starting with **Amiberry v4.2**, you can use GPIO pins to control activity LEDs. This works only in Linux builds compiled with GPIO support; the official packages don't include it.

This guide serves as documentation on how you can use this feature. It's meant for advanced users who know what they are doing! :)

## Limitations

These limitations exist in the current implementation, but might be improved/expanded in future updates:

- Currently, only GPIO 18, 23 and 24 on `/dev/gpiochip0` are supported.
- The 3 pins are internally labeled as Red (GPIO 18), Yellow (GPIO 23) and Green (GPIO 24).
- The LEDs are used for DFx (Red), HDD (Yellow) or Power (Green) activity only for now.

Please refer to this diagram as an example on where the GPIO pins are located on the board:
https://pinout.xyz/

## Hardware requirements

- LEDs to connect to the GPIO pins, with any resistors as necessary. Make sure you know what you're doing, or you may end up burning up your device!
- Currently, only GPIO pins 18, 23 and 24 are supported.
- Appropriate wiring, including grounding. Again, make sure you know what you're doing here.

## Software requirements

1. Amiberry uses `libgpiod` (version 1 or 2) to communicate with the GPIO pins, so you'll need to install that first:

- for Debian/RPI-OS systems: `sudo apt update && sudo apt install libgpiod-dev` 

- for Arch/Manjaro systems: `sudo pacman -S libgpiod` 

2. You will need to compile Amiberry from source with the `USE_GPIOD` CMake option, which is off by default (see [Compile from Source](Compile-from-source)):

```
cmake -B build -DUSE_GPIOD=ON
cmake --build build -j4
```

3. Finally, elevated permissions are required to access the GPIO pins. This means that you will have to either run Amiberry as `root` (e.g. with `sudo`) or modify the system's permissions to allow a normal user access.

An (unsupported, may not work for you) example of how you can do that is shown below, but proceed at own risk - there is a reason GPIO access requires root permissions! :)

> Create a gpiod group, add user to it and add a file to the /etc/udev/rules.d/ to assign the gpiochips to the gpiod group and give rw privileges.

```
sudo groupadd gpiod
sudo usermod -G gpiod <user>
```

> For gpiochip 0: Create `/etc/udev/rules.d/60-gpiod.rules`
> with:

```
# udev rules for gpio port access through libgpiod
SUBSYSTEM=="gpio", KERNEL=="gpiochip0", GROUP="gpiod", MODE="0660"
```

> Verify you have permission by `ll /dev/gpio*`.

> This breaks the CLI permissions for the `libgiod` utilities, `gpiodetect`, `gpioset` etc. You will need to use `sudo` for them, but you can run you programs without needing `sudo`.

> Then reboot.