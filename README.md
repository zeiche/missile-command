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
| Commodore 64 | `missile-c64.prg` | Load it and `RUN` (it starts from a BASIC line), or run it from an Ultimate menu |
| Commodore 64 | `missile-c64.d64` | Disk image: `LOAD"*",8` then `RUN` |
| Atari 800 / XL / XE | `missile-atari800.atr` | Boot the disk image |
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

## VirusTotal: the Windows release

| File | SHA-256 | VirusTotal |
|---|---|---|
| `missile-windows-x64.exe` | `82a73c23b11d00fcbad6881d7016cb045733f11b636b65a0f8fc0dd85125db6c` | [1 of 74 engines flag it (APEX)](https://www.virustotal.com/gui/file/82a73c23b11d00fcbad6881d7016cb045733f11b636b65a0f8fc0dd85125db6c) |
| `missile-windows-arm64.exe` | `750b8c760ef2592fdba6223c0199150af293453c52c9550c80b6299c9381e63d` | [0 of 74 engines flag it](https://www.virustotal.com/gui/file/750b8c760ef2592fdba6223c0199150af293453c52c9550c80b6299c9381e63d) |

**Disclaimer, `missile-windows-x64.exe`:** one VirusTotal engine of 74 (APEX) flags this file as
malicious; the other 73 do not. APEX's verdict is a heuristic score, not a match to known
malware. The same flag appears on the build kit's empty template program, which contains no game
code, and no change to the program was found that clears it. The exe is not code-signed. It is
published as built, with its SHA-256 above so a copy can be checked against it. If you would
rather not run a flagged file, use `missile-windows-arm64.exe` (no engine flags it) on an ARM
PC, or another build. The files are provided as is, without warranty; run them at your own risk.

Missile Command is a trademark of Atari. This is an unofficial conversion.
