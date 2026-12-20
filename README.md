# Sega SG-1000 core for the Game Bub

This is the Sega SG-1000 core for the [Game Bub](https://github.com/elipsitz/gamebub), loaded from the SD card. It
is the MiSTer core ([SMS_MiSTer](https://github.com/MiSTer-devel/SMS_MiSTer)) glued to Eli's Game Bub framework
(1.1.0-beta4). It is not an official Game Bub core, I just ported it.

The SG-1000 is close enough to the Master System that the MiSTer core runs both. The bitstream here has the same
logic as the Master System one, only the settings and the file type are different.

The sources are the same for my three Sega 8-bit cores: [gamebub-sms](https://github.com/florin-byte/gamebub-sms) has the Master System and [gamebub-gg](https://github.com/florin-byte/gamebub-gg) the Game Gear.

If you only want to play, take the zip from the [releases](../../releases), you don't need to build anything.

## What was tested

On my rev2 I tested this core in October, with my firmware: games, sound, battery saves, save states and the button swap.
The build of this release (20 Dec) I ran on my rev2 with my firmware.
Not tested by me: rev4 (I don't have one), the official firmware and its save states, the dock.

## Install

1. Copy `cores/Retro-Bub.SG1000` from the zip for your board to the `cores` folder of your SD card. With my firmware
   ([retrobub-firmware](https://github.com/florin-byte/retrobub-firmware)) take the one from `retrobub-firmware/cores/`.
2. Games are `.sg`. The battery save goes next to the rom as `<rom>.sav`.

It needs firmware 1.0.3 or newer. No bios is needed.

## Controls

A and B are buttons 1 and 2, Start is Pause. One player. The light gun, the paddle and the keyboard are not supported.

## Settings

- State Slot, Save State, Load State: see below.
- System: only SG-1000. It is there because the core reads it from the settings, it turns on the palette of the
  SG-1000's video chip (TMS9918).
- Video: NTSC (60 Hz) / PAL (50 Hz). NTSC by default.
- No Sprite Limit: no limit of sprites per line (less flicker, but not like the real console).
- Z80 Turbo: runs the Z80 faster. Off by default.
- Scaling: Sharp Bilinear / Bilinear / Nearest / Integer. Integer is the largest whole scale that fits, centered.
- Reset.

Cheats (Game Genie and Pro Action Replay) need my firmware: put the `.cht` file next to the rom or in
`/cheats/Sega - SG-1000/` on the card, the folder name of the libretro database.

## Save states

- Official firmware: four slots in one file, `<rom>.sgstates`, loaded when the game starts and written when you exit the
  game normally. **States saved during the session are lost if you power off or the game crashes before a normal
  exit.**
- My firmware: each state is written right away as `<rom>.ss0` to `.ss3`.

There is no conversion between the two. How this works inside is explained in the
[Game Gear README](https://github.com/florin-byte/gamebub-gg#save-states).

## Building the bitstream

What you need: Java 17, Python 3 with `edalize==0.6.7` (see `fpga/framework/requirements.txt`) and Vivado (I use
2025.2). On an Apple Silicon Mac the `firtool` that Chisel downloads needs Rosetta 2. On Windows the scripts use
`fpga/mill.bat` by themselves.

1. Generate the Vivado project, from the root of the repo:

   ```bash
   python3 scripts/rev2/make_vivado_bundle.py --core-class net.gamebub.core.sms.HandheldSms --name sg1000 --target gamebub_rev4
   ```

   You get `dist/vivado/sg1000-gamebub_rev4.zip` (and the same folder unpacked next to it). The script is in
   `scripts/rev2/` only because it started there, `--target` is the board (`gamebub_rev1` to `gamebub_rev4`).

2. Run Vivado in that folder: `make` on Linux, `build.bat` on Windows (set `VIVADO` to your `vivado.bat` if you have
   more than one). At the end you have `sg1000-gamebub_rev4.bit`.

Build from a git clone, the firmware build needs the commit hash.

I use `make_vivado_bundle.py` and not Eli's `fpga/scripts/build_core.py` because it tells Vivado the right language
for every file: `VM2413` has to be read as VHDL-93 (it uses `Release`, which is a keyword in VHDL-2008), and so does
`xilinx_ram.vhd` (a shared variable for the dual port RAM).

## Where things are

- `fpga/src/main/scala/net/gamebub/core/sms/`: my glue for the core. `HandheldSms` is `HandheldSmsBase` with
  `gameGear = false`.
- `fpga/vendor/sms_mister/`: the MiSTer code. Its `README.md` says what I changed and why.
- `fpga/src/main/vhdl/sms/xilinx_ram.vhd`: the RAMs the MiSTer code expects, for Xilinx.
- `metadata/`: the json files for the official firmware; `sdcard/savestate-firmware/`: the ones for my firmware.
- `scripts/rev2/`: my scripts. `sms_test_sim.sh` is a simulation of the core. The other scripts in `scripts/` are Eli's.

## License and credits

- My code here (the glue for the core, the scaler, the scripts, what I added in the firmware; the list is in
  `THIRD-PARTY.md`) is GPL-2.0-or-later (`LICENSE-GPL-V2`, `LICENSE-GPL-V3`). The firmware as a whole stays
  GPL-3.0-only, because it is Eli's GPL-3.0-only program.
- Eli's framework and firmware, also with my changes in his files, keep his licenses: CERN-OHL-S-2.0 for `fpga/`
  (`LICENSE-CERN-OHL-S`), GPL-3.0-only for the firmware and the scripts (`LICENSE-GPL-V3`).
- The MiSTer core: SMS_MiSTer has no license file and most of its files have no license header. Some parts have
  their own licenses, two of them with a non-commercial clause (the FM sound chip VM2413 and the 93C46 EEPROM from
  Genesis Plus GX). Everything is listed in `THIRD-PARTY.md`.

Thanks to Ben for the original Master System core, to the SMS_MiSTer people, to Eli for the Game Bub, to
minuitfranck and Jeremy O'Brien for the parts I took from their ports, to Toady M for Nearest scaling.

"Game Bub" is Eli's project and trademark, this is a community port. "Sega", "Master System" and "SG-1000" belong to
their owners. No bios and no games in here.
