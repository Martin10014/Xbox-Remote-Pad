<img src="remote-pad.png" alt="" width="96" height="96">

# Xbox Remote Pad

Use your Windows PC’s keyboard and mouse as an Xbox controller while playing your console through the **Xbox PC app**.

[Download Xbox Remote Pad for Windows](https://github.com/Martin10014/Xbox-Remote-Pad/releases/latest)

## Getting started

1. Download and run **Xbox-Remote-Pad-Setup-1.0.1-x64.exe** on 64-bit Windows 10 or 11. Setup requires administrator access and installs the signed ViGEmBus driver if it is missing. This release requires .NET Framework 4.8 or newer.
2. Open **Xbox Remote Pad** from the Start menu, then start or resume your console stream in the Xbox PC app.
3. Focus the stream and press **F8** to capture your keyboard and mouse. Press **Esc** or **F8** to release them. The Windows cursor is hidden during capture. Switching windows also releases capture and restores the cursor.

| Controller input | Default |
| --- | --- |
| Left stick | WASD |
| Right stick | Mouse movement |
| A / B / X / Y | Space / C / R / F |
| Left / right trigger | Right / left click |
| Left / right bumper | Q / E |
| View / Menu | Tab / Enter |
| Left / right stick click | Left Shift / middle click |
| D-pad | Arrow keys |
| Xbox button | Backtick |

Open the mapper to change bindings and mouse sensitivity. A game’s controller dead zone and turn-speed limit still apply.

If the stream misses your input, close any previous mapper instance, start **Xbox Remote Pad**, and reconnect the stream so the Xbox app can see the virtual controller. When switching back to a gamepad connected to the PC, close Xbox Remote Pad to free its controller slot.

Xbox Remote Pad is an independent utility from Gekko. Xbox is a Microsoft trademark. This release uses the retired [ViGEmBus driver](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0). The app and setup executable are unsigned. Each release includes a SHA-256 checksum for the setup download.

## Support Gekko

[Support Gekko on Patreon](https://www.patreon.com/GekkoWasTaken). Optional monthly support helps fund Gekko’s free apps, tools and projects.
