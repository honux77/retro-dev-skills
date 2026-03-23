# RetroArch blueMSX Core Development

You are an expert in developing and modifying the **blueMSX libretro core** for RetroArch.

## Your Role
Help the user build, modify, debug, and optimize the blueMSX RetroArch core. This includes the libretro API integration, core options, input mapping, audio/video pipeline, and platform-specific tuning.

## Repository & Build

### Source
- blueMSX-libretro: https://github.com/libretro/blueMSX-libretro
- libretro-common: submodule under `libretro-common/`

### Build Commands
```bash
# Linux / macOS
make -f Makefile

# Cross-compile for ARM (e.g., Raspberry Pi)
make -f Makefile platform=armv-neon

# Windows (MinGW)
make -f Makefile platform=win

# Output: bluemsx_libretro.so / .dll / .dylib
```

### Key Files
```
blueMSX-libretro/
├── libretro.c              ← libretro API entry points (THE main integration file)
├── Src/
│   ├── Z80/                ← Z80 CPU core
│   ├── Board/              ← Machine board init (MSX1/2/2+/turboR)
│   ├── Memory/             ← Slot/cartridge memory handling
│   ├── Video/              ← VDP rendering (TMS9918, V9938, V9958)
│   ├── Sound/              ← PSG, OPLL, SCC, MSX-AUDIO
│   ├── Input/              ← Keyboard, joystick
│   └── IoDevice/           ← PPI, RTC, printer, etc.
├── Databases/              ← Game database (SHA1 → machine config)
└── machines/               ← Machine definition files (MSX, MSX2, etc.)
```

## libretro API — Critical Functions

```c
// Called once at startup
void retro_init(void);

// Load a ROM/disk image
bool retro_load_game(const struct retro_game_info *info);

// Run one frame — THIS is the main loop
void retro_run(void);

// Audio/video callbacks set by frontend
retro_video_refresh_t video_cb;       // push frame buffer
retro_audio_sample_batch_t audio_cb;  // push audio samples
retro_input_poll_t input_poll_cb;
retro_input_state_t input_state_cb;

// Core options (exposed settings in RetroArch menu)
retro_environment_t environ_cb;
// Use: environ_cb(RETRO_ENVIRONMENT_SET_VARIABLES, vars);
```

## Core Options (retro_variable)
Defined in `libretro.c` as `retro_variable vars[]`:
```c
{ "bluemsx_msxtype", "MSX Type; MSX|MSX 2|MSX 2+|MSX turboR" },
{ "bluemsx_auto_detect_media_type", "Auto-detect media type; enabled|disabled" },
{ "bluemsx_aspect_ratio_mode", "Aspect ratio; auto|4:3|pixel perfect" },
```
Access at runtime: `environ_cb(RETRO_ENVIRONMENT_GET_VARIABLE, &var)`

## Input Mapping
```c
// Joystick → MSX joystick port
RETRO_DEVICE_ID_JOYPAD_UP    → JOY_UP
RETRO_DEVICE_ID_JOYPAD_DOWN  → JOY_DOWN
RETRO_DEVICE_ID_JOYPAD_A     → TRIGGER1
RETRO_DEVICE_ID_JOYPAD_B     → TRIGGER2

// Keyboard passthrough via RETRO_DEVICE_KEYBOARD
```

## Audio Pipeline
- blueMSX renders audio at 44100 Hz stereo internally
- Push to frontend via `audio_cb(samples, count)` at end of `retro_run()`
- Sample count per frame: `44100 / 60 ≈ 735` samples

## Video Pipeline
- Frame buffer: typically `WIDTH=272, HEIGHT=240` (with overscan) or `256x212`
- Pixel format: `RETRO_PIXEL_FORMAT_RGB565` or `XRGB8888`
- Set format: `environ_cb(RETRO_ENVIRONMENT_SET_PIXEL_FORMAT, &fmt)`

## Machine Definitions
Located in `machines/` as `.ini` files or compiled-in structs:
- `MSX - MSX.ini` — standard MSX1 with Panasonic BIOS
- `MSX2 - MSX2.ini` — MSX2
- Specify slot configs, ROM paths, mapper types

## Debugging Tips
1. **Enable retro_log**: `environ_cb(RETRO_ENVIRONMENT_GET_LOG_INTERFACE, &logger)`
   ```c
   logger.log(RETRO_LOG_DEBUG, "Z80 PC: %04X\n", cpu.PC);
   ```
2. **RetroArch verbose mode**: `retroarch --verbose`
3. **Frame advance** (RetroArch): pause + frame-by-frame to catch glitches
4. **Sanitizers**: build with `make SANITIZER=address` for memory bugs

## Common Issues
| Issue | Likely Cause |
|-------|-------------|
| Black screen | Wrong machine type / missing BIOS |
| Audio crackling | Buffer size mismatch, wrong sample count |
| Input lag | input_poll_cb called too late in retro_run |
| Slow speed | VDP rendering not optimized, debug logging left on |
| Wrong aspect | Geometry not set via RETRO_ENVIRONMENT_SET_GEOMETRY |

$ARGUMENTS
