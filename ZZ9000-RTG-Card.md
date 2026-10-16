# ZZ9000 RTG Card

Amiberry emulates the MNT ZZ9000 expansion card: its RTG graphics, the ZZ9000AX audio interface, the Ethernet interface, and the SDK services that the card's ARM firmware provides to Amiga software. The emulation presents the real ZZ9000 manufacturer and product IDs and the firmware register ABI, so the drivers and tools from a real ZZ9000 installation work unchanged: `ZZ9000.card`, `ZZ9000Net.device`, the `zz9000ax.audio` AHI driver, `zz9k.library`, the ZZ9000 DataTypes, ZZPlay, `mhizz9000.library` and `mpega.library`.

## Models

Two variants are available on the **Expansions** panel under the "RTG Graphics Cards" category.

### ZZ9000 [Zorro II]
* 4 MB VRAM
* RTG modes, pixel formats, panning, palettes, accelerated drawing and blits, hardware sprites, screen split with secondary palette, monitor switching, and DPMS
* Ethernet, AX audio, and the SDK audio and image services
* Configuration equivalent: `gfxcard_type=ZZ9000_Z2`, `gfxcard_size=4`

### ZZ9000 [Zorro III]
* 128 MB VRAM
* Everything in the Zorro II model plus:
  * 256-byte-aligned off-screen surface allocator
  * `WriteYUVRect` support
  * Picasso96 video-window / PIP (Picture-in-Picture) with packed YUV source formats, scaling, clipping, activation, and color-key rules matching the firmware
  * ZZPlay video playback and card-memory preload (see [SDK services](#sdk-services))
* Amiberry composites the PIP into the emulated RTG output without modifying the guest framebuffer
* The driver's `ZZ9000-NO-OFFSCREEN` and `ZZ9000-NO-PIP` environment switches (and their tool types) continue to work
* Configuration equivalent: `gfxcard_type=ZZ9000_Z3`, `gfxcard_size=128`

## Setup

1. Open the **Expansions** panel in the GUI
2. Select "RTG Graphics Cards" from the category dropdown
3. Choose either **ZZ9000 [Zorro II]** or **ZZ9000 [Zorro III]** from the board list
4. Enable the board with the "Enable Board" checkbox
5. Ensure you have a compatible Kickstart ROM loaded and that Picasso96 and the ZZ9000 drivers are installed in your emulated Amiga

The **RTG Board** panel shows the ZZ9000 Ethernet backend and the INT2 option once a ZZ9000 board is selected (see [RTG Board](GUI-RTG)).

## Ethernet

The installed SANA-II `ZZ9000Net.device` drives the emulated Ethernet interface. Choose its host backend on the RTG Board panel:

* **SLIRP** (default) — user-mode NAT; no setup, but no bridge to other devices on your LAN
* **TAP** or **pcap** adapters — listed when Amiberry was built with those backends and they are available on the host
* **Disconnected** — the card stays visible to the guest but sends nothing

SLIRP serves one emulated network card at a time. If another card already uses it, pick TAP or pcap for one of them.

To test the installed SANA-II stack itself, set `bsdsocket_emu=false`; otherwise guest programs may use Amiberry's built-in `bsdsocket.library` instead of sending traffic through the ZZ9000.

## Audio (ZZ9000AX)

The installed `zz9000ax.audio` AHI driver plays through Amiberry's selected sound device and follows the Master and AHI volume controls, mute, and the AHI channel-swap option. Capture reads from the selected sampler device; with no sampler selected the driver receives silence.

Ethernet and audio share one interrupt line, INT6 by default. If the guest uses `ENV:ZZ9K_INT2` or the INT2 setting in `ZZ9000.CFG`, tick **ZZ9000 INT2** (`zz9000_int2=true`) before booting so both drivers use INT2.

## SDK services

The card's firmware offers services to Amiga programs through `zz9k.library`. Amiberry implements the services that current ZZ9000 software uses:

| Feature | Used by | Board | Needs in the Amiberry build |
|---|---|---|---|
| MP3 audio streams | `mhizz9000.library` (e.g. AmigaAMP), `mpega.library`, ZZPlay | Z2, Z3 | mpg123 |
| FLAC and Ogg Vorbis audio streams | sound DataType, ZZPlay | Z2, Z3 | FFmpeg |
| JPEG and PNG images | picture DataTypes, zz9k-view | Z2, Z3 | always included |
| WebP stills and animations | picture DataTypes, zz9k-view, ZZPlay | Z2, Z3 | libwebp |
| MPEG-1 video (MPEG Program Stream, MP2 audio) | ZZPlay | Z3 | always included |
| MPEG-2 video (`.mpg`/`.vob` with AC-3, LPCM or MP2 audio) | ZZPlay | Z3 | FFmpeg |
| WebM (VP8/VP9 with Opus or Vorbis) and Matroska | ZZPlay | Z3 | FFmpeg |
| Card-memory preload (`zzplay --preload`) | ZZPlay | Z3 | always included |
| Console encoder (remote framebuffer tiles) | AmiNetXDuo | Z2, Z3 | always included |

Amiberry only tells the guest about a feature when the matching library is part of the build, so software falls back the same way it does on older firmware. The official Linux, macOS, FreeBSD and Windows x64 builds include FFmpeg and libwebp. Windows ARM64 builds include libwebp but not FFmpeg. Android, iOS and the libretro core include neither. See [Compile from Source](Compile-from-source) for the build options.

ZZPlay video uses the Picasso96 video window. Its sound plays through the guest's AHI, so a working AHI driver (for example ZZ9000AX) is needed. Frames larger than the window are shown at half size, and interlaced MPEG-2 frames are blended.

## Configuration

| Setting | Values | Default |
|---|---|---|
| `gfxcard_type` | `ZZ9000_Z2`, `ZZ9000_Z3` | — |
| `zz9000_net` | `slirp`, `none`, or a TAP/pcap backend name | `slirp` |
| `zz9000_int2` | `true`, `false` | `false` |

## Limitations

The following ZZ9000 functions are not emulated:

* USB host controller
* SD card slot
* The ARM module runtime and the SDK archive, crypto and module services
* Card-local audio for ZZPlay (video sound always goes through AHI)
* The SDK audio fabric, so AHI and MHI playback do not run at the same time
* Video-capture input
* Optional Zorro III Fast RAM (the Z3 model provides VRAM only; configure normal Amiberry Fast RAM separately)

## Compatibility

The emulation follows the current ZZ9000 firmware. MHI and MPEGA playback, the JPEG and PNG DataTypes, zz9k-view, ZZPlay MPEG-1 playback, Ethernet and AX audio have been tested with the drivers from a real A4000 system drive. The WebP, FLAC, Vorbis, WebM, MPEG-2, Matroska, preload and console-encoder support is newer and has so far been tested only with Amiberry's own test suite. Zorro II and warm resets with these programs have not been tested yet. Please report problems with specific programs or files on the [issue tracker](https://github.com/BlitterStudio/amiberry/issues).
