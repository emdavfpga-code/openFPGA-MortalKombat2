# Mortal Kombat II for Analogue Pocket

An openFPGA core for the Analogue Pocket that runs Midway's **T-Unit** arcade hardware: TMS34010 CPU at 50 MHz, DMA blitter, DCS 2K sound on an ADSP-2105.

| Game | MAME set | ROM file |
|---|---|---|
| Mortal Kombat II (rev L3.1) | `mk2.zip` | `mk2.rom` |

It appears on the Pocket under **Arcade > Mortal Kombat II**. Tested on hardware: full speed, sound, CMOS saves. In simulation its CPU trace matches MAME for 2 million instructions, and 720 frames plus 13 s of audio match MAME's output.

## Install
1. Download the latest zip from **Releases** and unzip it onto the root of your SD card.
2. Build `mk2.rom` from your own MAME `mk2.zip`: follow `Assets/mk2/common/README.txt` (a small Python 3 tool is included in `rom_builder`).

**No game ROMs are included or provided.**

## Controls
Y High Punch, B Low Punch, X High Kick, A Low Kick, R Block, L Block 2, Select Coin, Start Start. Core Settings has the DIP switches (Violence, Blood, Low Blows, ...), Service Menu and Service Credit.

## Credits
- **Gm0rk**: the [Midway Wolf Unit MiSTer core](https://github.com/Gm0rk/Arcade-Midway-Wolf-Unit_MiSTer) whose CPU, blitter, video and DCS sound this core is derived from.
- **EmDav**: T-Unit board, DCS 2K sound mapping, T-Unit video timing, MK2 protection, Analogue Pocket port.
- Analogue: openFPGA core template. MAME: hardware reference used for verification.

## Source and license
GPL-3.0 (see `LICENSE`). The complete source (Quartus project, tools, simulation) is attached to each release as the `source` zip. Mortal Kombat is a trademark of its owners; this project contains no game code or data.
