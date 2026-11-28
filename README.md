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

On every platform, KEYS fire from A (Alpha), S (Delta) and D (Omega) bases. 1/2 starts one-player and two-player games, respectively. SPACE fires from the base nearest the cursor (not yet on the Commodore 64).

| Machine | Controller | Fire from the base nearest the cursor | Other keys |
|---|---|---|---|
| Commodore 64 | 1351 mouse in port 1, or a joystick in port 2 | Mouse left button or joystick fire (mouse right button: the centre base) | |
| Atari 800 / XL / XE | A joystick in port 1, or a Trak-Ball (CX22) in port 2 | Joystick fire or the Trak-Ball's button | Esc: start over |
| Amiga | Mouse (required) | Left button | Arrow keys move the cursor |
| Atari ST | Mouse (required) | Left button | Arrow keys move the cursor |
| Linux | Mouse (required) | Click | Alt+Enter or F11: full screen. 6: hide or show the control panel. 7: trackball-style mouse. Esc: quit |
| macOS | Mouse (required); on a touch screen, 8 or `--touch` gives the on-screen control panel | Click | 6: hide or show the control panel. 7: trackball-style mouse. 8: touch on or off |
| Windows | Mouse (required); on a touch screen, the on-screen control panel | Click | Alt+Enter or F11: full screen. 6: hide or show the control panel. 7: trackball-style mouse. 8: touch on or off. Esc: quit |
