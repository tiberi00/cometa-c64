# Cometa for the Commodore 64

An expansion board for the **real** Commodore 64, with its own windowed operating system.
**Website: [cometaboards.eu](https://cometaboards.eu)**, with more photos, a video and the game SDK. [Italiano](LEGGIMI.md)

![The board in a C64](photos/1_board_in_c64.jpg)

> **Status: beta.** The board and Cometa work on the author's PAL C64. They still need testing on other machines, and NTSC is untested.

## The board

It plugs into the expansion port and is built around a Sipeed Tang Primer 20K FPGA module. Programs still run on the C64's own 6510, and the normal video output keeps working. The board adds:

- HDMI video and sound over one cable, with no changes inside the C64
- a 16 MB REU (programs started from Cometa see 8 MB of it, the rest is used by the system)
- a microSD card that programs load from as device 8
- a 32-bit RISC-V coprocessor you can program in C
- an extra channel for sampled sound over HDMI

## Cometa, the operating system

![Cometa desktop](https://cometaboards.eu/img/desktop.jpg)

- a 640x480 desktop with the C64 screen in a window or full screen
- up to four programs open, each in its own window. One runs at a time: RESTORE freezes it, and one click on another window's title bar button resumes that one
- New BASIC opens another clean BASIC in its own window
- optional scanlines in full screen
- file browser, SID player, picture viewer and hex viewer
- tools to write a .D64 to a real floppy, and to save a floppy as a .D64
- a C editor and the cc65 compiler, both running on the board
- mouse or joystick, in English and Italian

## Download

**[Cometa 0.19 beta](download/Cometa-0.19-beta.zip)**: unzip it, then copy what is inside the folder to the root of a FAT32 microSD card. On the C64 type `LOAD"COMETA",8` and `RUN`. The steps are in `README.TXT`.

It only works with the Cometa board. GEOS and commercial games are not included.

## Manuals

| | |
|---|---|
| [User manual](manuals/UM-01_User_Manual.pdf) | installing and using Cometa |
| [C programming guide](manuals/CG-01_C_Programming_Guide.pdf) | C programs for the C64 and the RISC-V |
| [Technical reference](manuals/TR-01_Technical_Reference.pdf) | how the board and Cometa work inside |
| [Game developer guide](manuals/SG-01-Game-Developer-Guide.pdf) | writing games with the SDK |

## Limits

- It is not a 1541 emulator. `.PRG` files that use the normal LOAD run from the microSD card. Games with their own fast loader need a real drive.
- It needs its own 5 V supply through USB-C.
- There is no freezer button, so games that disable RESTORE can't be frozen.

## More pictures

| | |
|---|---|
| ![Board from the side](photos/2_board_side.jpg) | ![C program compiled on the board](photos/4_c_program_compiled_on_c64.jpg) |
| ![GEOS with two drives](photos/5_geos_two_drives.jpg) | ![Perigeo on a real C64](photos/6_perigeo_game.jpg) |
| ![Perigeo](photos/8_perigeo_boss_simulator.png) | |

The files with `simulator` in the name are screenshots from the simulator. The others are photos of a real C64.

## Problems and questions

Please open an issue and include your C64 board revision, PAL or NTSC, and what else is connected.

## Rights

© 2026 the author of Cometa. You may download and use these files with the board. Please ask before you redistribute them. cc65 and LLVM compiler-rt, included in the ZIP, keep their own licences (in its `DOCS` folder). Commodore 64 and GEOS are trademarks of their owners. This project is not affiliated with or endorsed by them.
