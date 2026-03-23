# retro-dev-skills

Claude Code custom slash commands for MSX retro game & emulator development.

## Skills

| Command | Description |
|---------|-------------|
| `/msx-fpga` | Mr. Core MSX FPGA development — Z80/VDP/PSG hardware, T80 core, Verilog patterns |
| `/msx-retroarch` | RetroArch blueMSX core — libretro API, audio/video pipeline, debugging |
| `/msx-analyze` | OpenMSX source analysis + MSX1/2/2+/turboR architecture reference |
| `/msx-code` | MSX example code — Z80 ASM, SDCC C, MSX-BASIC |

## Usage

Clone this repo and open it in Claude Code. The slash commands become available automatically.

```bash
git clone https://github.com/honux77/retro-dev-skills
cd retro-dev-skills
claude  # open Claude Code here
```

Then in Claude Code:
```
/msx-fpga V9938 VDP interrupt timing implementation
/msx-retroarch add scanline filter core option
/msx-analyze how does OpenMSX implement Konami SCC mapper?
/msx-code Z80 assembly sprite animation example
```

## Target Platforms

- **MSX1 / MSX2 / MSX2+ / MSXturboR**
- Mr. Core (MiSTer FPGA framework)
- RetroArch blueMSX libretro core
- OpenMSX emulator
