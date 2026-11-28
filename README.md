# Missile Command

Atari's 1980 arcade game (Dave Theurer, Rich Adam), converted from the arcade program to
seven machines. Ported by Claude and zeiche.

Download from [Releases](../../releases). Each release lists every file's SHA-256 and its
VirusTotal result.

![Title](screenshots/missile-c64-title.gif)
![Demo](screenshots/missile-c64-demo.gif)

## The files

| Machine | File | How to start it |
|---|---|---|
| Commodore 64 | `missile-c64.prg` | `LOAD"*",8,1` from a disk, or run it from a cartridge / Ultimate menu |
| Commodore 64 | `missile-c64.d64` | Disk image: `LOAD"*",8,1` then `RUN` |
| Atari 800 / XL / XE | `missile-atari800.atr` | Boot the disk image (no BASIC needed) |
| Amiga | `missile-amiga.adf` | Self-booting disk: insert and reset |
| Atari ST | `missile-atarist.st` | Self-booting disk: the program starts from `\AUTO\` |
| Linux x64 / arm64 | `missile-linux-x64`, `missile-linux-arm64` | `chmod +x` and run; nothing to install |
| macOS | `missile-mac-unsigned.zip` | Unzip; the app is not signed by a developer certificate, so the first time: Control-click it, choose Open, then Open again |
| Windows x64 / arm64 | `missile-windows-x64.exe`, `missile-windows-arm64.exe` | Run the exe |

## Controls

Every machine:

- **A, S, D** fire from the left, centre and right base (the cabinet's three buttons).
- **1** starts a one-player game, **2** a two-player game.

| Machine | Aiming | Other fire |
|---|---|---|
| Commodore 64 | 1351 mouse in port 1, or joystick in port 2 | Mouse left button / joystick fire: the nearest base; mouse right button: the centre |
| Atari 800 | Trak-Ball (CX22) in port 1, or joystick in port 2 | Its button: the nearest base. Esc: cold start |
| Amiga, Atari ST | Mouse (the trackball), or the arrow keys | Left button or Space: the nearest base |
| Linux, Windows, macOS | The cursor goes where the mouse points; **7** switches to trackball-style relative mouse | Click or Space: the nearest base. **6** hides or shows the control panel. Alt+Enter or F11 (or `--full`): full screen (Linux, Windows) |

A Windows screen that takes two or more fingers shows the touch control panel (`--touch` forces it).

Missile Command is a trademark of Atari. This is an unofficial conversion.
