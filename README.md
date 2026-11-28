# Missile Command

Atari's 1980 arcade game (Dave Theurer, Rich Adam), converted from the arcade program to
seven machines. Ported by Claude and zeiche.

Download from [Releases](../../releases).

Images below are from the Commodore 64 version.

![Title](screenshots/missile-c64-title.gif)
![Demo](screenshots/missile-c64-demo.gif)

## The files

| Machine | File | How to start it |
|---|---|---|
| Commodore 64 | `missile-c64.prg` | Load it and `RUN` (it starts from a BASIC line), or run it from an Ultimate menu |
| Commodore 64 | `missile-c64.d64` | Disk image: `LOAD"*",8` then `RUN` |
| Atari 800 / XL / XE | `missile-atari800.atr` | Boot the disk image |
| Amiga | `missile-amiga.adf` | Self-booting disk: insert and reset |
| Atari ST | `missile-atarist.st` | Self-booting disk: the program starts from `\AUTO\` |
| Linux x64 / arm64 | `missile-linux-x64`, `missile-linux-arm64` | `chmod +x` and run; nothing to install |
| macOS | `missile-mac-unsigned.zip` | Unzip; the app is not signed by a developer certificate, so the first time: Control-click it, choose Open, then Open again |
| Windows x64 / arm64 | `missile-windows-x64.exe`, `missile-windows-arm64.exe` | Run the exe |

## Controls

What to plug in:

- **Commodore 64:** 1351 mouse in port 1, or a joystick in port 2.
- **Atari 800:** a joystick in port 1, or a Trak-Ball (CX22) in port 2.
- **Amiga, Atari ST, Linux, macOS, Windows:** a mouse (required).

| Control | Effect |
|---|---|
| Mouse, Trak-Ball or joystick | Move the cursor |
| A, S, D | Fire from the left, centre or right base |
| Mouse button, Trak-Ball button or joystick fire | Fire from the nearest base |
| 1 / 2 | Start a one- or two-player game |
