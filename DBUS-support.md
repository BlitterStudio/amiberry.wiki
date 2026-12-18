# D-Bus Support

Amiberry 8.5.0 removed D-Bus support. The `USE_DBUS` build option and the `com.blitterstudio.amiberry` D-Bus interface no longer exist.

Use the [IPC socket](IPC-Socket-support) instead. It works on Linux, macOS, FreeBSD, Haiku and Windows and is on by default. Every D-Bus method has an IPC command with the same name and arguments: `QUIT`, `PAUSE`, `RESUME`, `RESET`, `SAVESTATE`, `LOADSTATE`, `SCREENSHOT`, `LOAD_CONFIG`, `GET_CONFIG`, `SET_CONFIG`, `DISKSWAP`, `QUERYDISKSWAP`, `INSERTFLOPPY`, `INSERTCD`, `GET_STATUS`, `SEND_KEY`, `READ_MEM` and `WRITE_MEM`.

A script that used `dbus-send` sends the same command as a tab-separated line to the socket instead:

```bash
# Before (Amiberry 8.4 and older)
dbus-send --session --dest=com.blitterstudio.amiberry \
  --type=method_call --print-reply / com.blitterstudio.amiberry.PAUSE

# Now
echo "PAUSE" | nc -U "${XDG_RUNTIME_DIR:-/tmp}/amiberry.sock"
```

See [IPC Socket Support](IPC-Socket-support) for the socket path, the full command list and a Python client.
