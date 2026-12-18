# IO Ports Panel

![PanelIO](images/panel_io.png)

This panel configures the Amiga's I/O ports: the parallel port printer and sampler, serial port, MIDI connections, and copy protection dongle emulation.

## Parallel Port

### Printer
* Configures Amiga parallel port printer output
* **none**: Disables parallel printer emulation
* **Print to file**: Prompts to choose a folder, then writes Amiga printer output to numbered `Print_###.dat` files in that folder
* Note: The printer and sampler share the parallel port; selecting one clears the other

### Sampler
* Selects an audio recording device connected to the parallel port for sampling. Set to "none" to disable. Only SDL audio devices are listed

### Stereo sampler
* Enable stereo audio sampling instead of mono. Only available when a sampler device is selected

## Serial Port

### Serial port selector
* Maps the Amiga's RS-232 serial port to a host serial port. Set to "None" to disable serial port emulation
* The list shows the host's serial ports, followed by these entries:
  * `LOOPBACK_SERIAL`: sends the Amiga's serial output back to its serial input
  * `TCP://0.0.0.0:1234`: listens on TCP port 1234 on all network interfaces and passes the serial data over the connection
  * `TCP://0.0.0.0:1234/wait`: the same, but Amiberry waits until a client connects before the emulation continues
* On Windows, Amiberry 8.6.0 and later can open the listed COM ports. Earlier Windows builds listed them but could not open them, and TCP entries did not open a listener

### Log serial output to a file

In builds containing [Amiberry #2871](https://github.com/BlitterStudio/amiberry/pull/2871), set `serial_port` in the machine’s `.uae` file. The serial port selector does not offer a file destination.

```ini
serial_port=FILE:/path/to/serial.log
```

Use a path in an existing writable folder. `FILE:` creates a regular file if needed and appends to it if it already exists. A path without `FILE:` also works for an existing regular file or, on POSIX hosts, an existing named pipe (FIFO). These destinations capture output only; they do not supply serial input to the guest.

This requires a build with serial emulation. The iOS and Mac App Store builds do not offer it.

### Shared
* Allow the host and the emulated Amiga to share access to the serial port simultaneously. Only available when a serial port is selected

### Host RTS/CTS
* Use hardware flow control (RTS/CTS signals) from the host serial port. Only available when a serial port is selected

### Direct
* Direct serial port access, bypassing the emulation layer. Only available when a serial port is selected

### uaeserial.device
* Enable UAE's custom serial device driver (uaeserial.device) for the Amiga. Only available when a serial port is selected
* A configuration loaded while emulation is running applies this setting at the next reset (Amiberry 8.6.0 and later)

### Serial status (RTS/CTS/...)
* Emulate serial port status lines including RTS, CTS, DTR, DSR, and CD. Only available when a serial port is selected

### Serial status: Ring Indicator
* Emulate the RI (Ring Indicator) serial line, used by modems. Only available when a serial port is selected

### CR/LF conversion
* Translate serial line endings between Amiga and host CR/LF conventions. Only available when a serial port is selected

## MIDI

### Out
* Connects the Amiga's MIDI output to a host MIDI device. Set to "none" to disable MIDI output

### In
* Connects a host MIDI input device to the Amiga's MIDI input. Only available when a MIDI output device is selected. Set to "none" to disable MIDI input

### Route MIDI In to MIDI Out
* Pass MIDI input directly through to MIDI output (MIDI thru). Only available when a MIDI input device is selected

## Protection Dongle

### Dongle selector
* Emulates a hardware copy protection dongle for specific games and software
* **none**: No dongle emulated
* **RoboCop 3**: RoboCop 3 dongle
* **Leader Board**: Leader Board dongle
* **B.A.T. II**: B.A.T. II dongle
* **Italy '90 Soccer**: Italy '90 Soccer dongle
* **Dames Grand-Maitre**: Dames Grand-Maitre dongle
* **Rugby Coach**: Rugby Coach dongle
* **Cricket Captain**: Cricket Captain dongle
* **Leviathan**: Leviathan dongle
* **Music Master**: Music Master dongle
* **Logistics/SuperBase**: Logistics/SuperBase dongle
* **Scala MM (Red)**: Scala MultiMedia red dongle
* **Scala MM (Green)**: Scala MultiMedia green dongle
* **Striker Manager**: Striker Manager dongle
* **Multi-player Soccer Manager**: Multi-player Soccer Manager dongle
* **Football Director 2**: Football Director 2 dongle
