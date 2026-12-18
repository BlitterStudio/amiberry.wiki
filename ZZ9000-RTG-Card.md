# ZZ9000 RTG Card

Amiberry emulates the MNT ZZ9000 expansion card: its RTG graphics, the ZZ9000AX audio interface, the Ethernet interface, and the SDK services that the card's ARM firmware provides to Amiga software. The emulation presents the real ZZ9000 manufacturer and product IDs and reports firmware version 3.0.0, matching [ZZ9000 firmware v3.0.0-rc1](https://github.com/BlitterStudio/zz9000-firmware/releases/tag/v3.0.0-rc1). The drivers and tools from a real ZZ9000 installation work unchanged: `ZZ9000.card`, `ZZ9000Net.device`, the `zz9000ax.audio` AHI driver, `zz9k.library`, the ZZ9000 DataTypes, ZZPlay, `zz9k-archive`, `mhizz9000.library` and `mpega.library`.

This page is an overview. The Amiberry repository documents each part in detail: [RTG emulation](https://amiberry.com/zz9000), [SDK services](https://amiberry.com/zz9000-sdk), [ZZ9000AX audio](https://amiberry.com/zz9000-audio) and [ZZ9000Net Ethernet](https://amiberry.com/zz9000-net).

## Models

Two variants are available on the **Expansions** panel under the "RTG Graphics Cards" category.

### ZZ9000 [Zorro II]
* 4 MB VRAM
* RTG modes, pixel formats, panning, palettes, accelerated drawing and blits, hardware sprites, screen split with secondary palette, monitor switching, and DPMS
* One Picasso96 video window (PIP) with a packed YUV 4:2:2 source of up to 224 KiB (352×288 fits, 640×360 doesn't). It needs the RC1 driver's generation-2 Zorro II layout, and Picasso96 must allocate the source through the driver's pool. In testing, `Picasso96API.library` 2.487 used ordinary board memory instead, and the driver refused the window.
* Ethernet, AX audio, and the SDK audio, image, archive and crypto services
* Configuration equivalent: `gfxcard_type=ZZ9000_Z2`, `gfxcard_size=4`

### ZZ9000 [Zorro III]
* 128 MB VRAM
* Everything in the Zorro II model plus:
  * 256-byte-aligned off-screen surface allocator
  * `WriteYUVRect` support
  * The RC1 masked planar-to-direct blit
  * ZZPlay video playback, DVD subtitles and menu highlights, and card-memory preload (see [SDK services](#sdk-services))
* Configuration equivalent: `gfxcard_type=ZZ9000_Z3`, `gfxcard_size=128`

On both models:

* Amiberry composites the video window into the emulated RTG output without changing the guest framebuffer. The driver's `ZZ9000-NO-PIP` environment switch and `VIDEOPIP` monitor tool type still work, and so do `ZZ9000-NO-OFFSCREEN` and `OFFSCREENBITMAPS` on Zorro III.
* `ZZGamma` and ZZTop's Display slider change the RTG picture's gamma live, including the video window and the sprite. `ZZGamma OFF` or an Amiga reset restores 1.00. The curve doesn't apply to the native chipset display.
* Both hardware sprite formats work: the two-bitplane image `ZZ9000.card` sends and the one-byte-per-pixel image with its own palette.
* The scan-out format override shows a 16-bit RGB565 screen as big-endian RGB 4-4-4-4, for software with a fixed 4-4-4-4 frame buffer.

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

With the RC1 driver:

* Playback uses direct PCM rings on Zorro III, and on Zorro II once the driver uses the generation-2 layout. Older drivers keep the legacy playback path.
* With `zz9k.library` revision 42 or later, the nearest, linear and cubic hardware-mixing AHI modes are available on both models. They mix up to 32 voices at 48 kHz. Use them for static samples such as tracker or game sounds, and the 16-bit stereo mode for streaming audio or recording.
* WHDLoad games that use `resload_Audio` can play CD audio tracks through the card. This needs a Zorro III ZZ9000, WHDLoad 21 or later with a `WHDLoad.Audio` plugin that includes the ZZ9000AX driver, `zz9k.library` 2.44 or later, and INT2 enabled in both Amiberry and the guest. Point WHDLoad's `Audio` option at a directory with tracks named `track01` to `track99`. Builds with mpg123 and FFmpeg play FLAC, 44.1 kHz WAV, MP3 and Ogg Vorbis tracks; other builds play WAV only. See [WHDLoad CD audio](https://amiberry.com/zz9000-audio#whdload-cd-audio).

The libretro core has neither AX audio, the direct PCM rings nor the hardware-mixing modes.

Ethernet and audio share one interrupt line, INT6 by default. If the guest uses `ENV:ZZ9K_INT2` or the INT2 setting in `ZZ9000.CFG`, tick **ZZ9000 INT2** (`zz9000_int2=true`) before booting so both drivers use INT2.

## SDK services

The card's firmware offers services to Amiga programs through `zz9k.library`. Amiberry implements the services that current ZZ9000 software uses:

| Feature | Used by | Board | Needs in the Amiberry build |
|---|---|---|---|
| MP3 audio streams and one-shot MP3 decode | `mhizz9000.library` (e.g. AmigaAMP), `mpega.library`, ZZPlay | Z2, Z3 | mpg123 |
| FLAC and Ogg Vorbis audio streams | sound DataType, ZZPlay | Z2, Z3 | FFmpeg |
| JPEG and PNG images, one-shot PNG decode | picture DataTypes, zz9k-view | Z2, Z3 | always included |
| WebP stills and animations | picture DataTypes, zz9k-view, ZZPlay | Z2, Z3 | libwebp |
| Archive decompression: raw DEFLATE, zlib, gzip, LZMA, LZMA2 and LHA members | `zz9k-archive` | Z2, Z3 (LHA batches on Z3 only) | always included |
| Crypto offload: SHA-1, SHA-256, HMAC, Poly1305, ChaCha20-Poly1305, AES-GCM, X25519, P-256 and ECDSA P-256 verification | AmiSSL with the RC1 ZZ9000 provider | Z2, Z3 | OpenSSL 3 (`USE_ZZ9000_CRYPTO`) |
| MPEG-1 video in Program or Transport Streams | ZZPlay | Z3 | always included |
| MPEG-2 video (`.mpg`/`.vob` with AC-3, LPCM or MP2 audio, or a Transport Stream with MP2) | ZZPlay | Z3 | FFmpeg |
| WebM (VP8/VP9 with Opus or Vorbis) and Matroska | ZZPlay | Z3 | FFmpeg |
| DVD subtitles and menu highlights sent by the player | ZZPlay and other players | Z3 | always included |
| Shared-buffer picture output and card-memory preload (`zzplay --preload`) | ZZPlay | Z3 | always included |
| Console encoder (remote framebuffer tiles) | AmiNetXDuo | Z2, Z3 | always included |

Amiberry only tells the guest about a feature when the matching library is part of the build, so software falls back the same way it does on older firmware. The official Linux, macOS, FreeBSD and Windows x64 builds include mpg123, FFmpeg and libwebp. Windows ARM64 builds include libwebp only. Android, iOS and the Mac App Store build include mpg123 and libwebp but not FFmpeg. The crypto offload needs OpenSSL 3 at build time and is never built for Android, iOS, the Mac App Store or the libretro core. The libretro core has none of the optional libraries. See [Compile from Source](Compile-from-source) for the build options.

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
* SD card slot (Amiberry doesn't read a `ZZ9000.CFG` from it)
* Firmware updates, AAR apps, the RasterIX module runtime and the SDK module services
* ZZPlay video on Zorro II (ZZPlay refuses video files there)
* Card-local audio for ZZPlay video (its sound always goes through AHI)
* RSA verification, signing and modular exponentiation in the crypto service
* The audio scene and meter commands, including the card's stereo separation control
* Video-capture input
* Optional Zorro III Fast RAM (the Z3 model provides VRAM only; configure normal Amiberry Fast RAM separately)

## Compatibility

The emulation follows ZZ9000 firmware 3.0.0-rc1. MHI and MPEGA playback, the JPEG, PNG and WebP picture DataTypes, the FLAC and Ogg Vorbis sound DataType, zz9k-view, ZZPlay MPEG-1, MPEG-2, WebM and Matroska playback, preload, the console encoder, Ethernet and AX audio have been tested with the drivers from a real A4000 system drive, including a warm reset during media, audio and network sessions. On a Zorro II board, `zz9k-archive`, `zz9k-view`, MHI, AHI and on-card audio have been tested. Please report problems with specific programs or files on the [issue tracker](https://github.com/BlitterStudio/amiberry/issues).
