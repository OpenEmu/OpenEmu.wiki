![OpenEmu Logo](https://i.imgur.com/I0vCcEj.png)

### Get OpenEmu
OpenEmu is available online at the [OpenEmu website](http://openemu.org).

An "experimental" release containing a strictly unsupported core plugin for Arcade systems is also available. Both releases can be downloaded from the [GitHub Releases page](https://github.com/OpenEmu/OpenEmu/releases).

See the [[User guide]] for usage documentation.

### Bugs and Support
Please first read the [contributing guide](https://github.com/OpenEmu/OpenEmu/blob/master/CONTRIBUTING.md) before you report bugs and other issues on the [GitHub issue tracker](https://github.com/OpenEmu/OpenEmu/issues) or on IRC ([#openemu @ OFTC](https://webchat.oftc.net/?channels=openemu)).

### Supported Systems
System | Cores
:---: | ---
**Atari 2600** | [Stella](https://stella-emu.github.io)
**Atari 5200** | [Atari800](https://atari800.github.io)
**Atari 7800** | [ProSystem](https://gitlab.com/jgemu/prosystem)
**Atari Lynx** | [Mednafen](https://mednafen.github.io)
**ColecoVision** | [CrabEmu](https://crabemu.sourceforge.net)
**Famicom Disk System** | [Nestopia](https://gitlab.com/jgemu/nestopia)
**Game Boy / Game Boy Color** | [Gambatte](https://github.com/sinamas/gambatte)
**Game Boy Advance** | [mGBA](https://mgba.io)
**Game Gear** | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX)
**Intellivision** | [Bliss](https://github.com/jeremiah-sypult/BlissEmu)
**NeoGeo Pocket** | [Mednafen](https://mednafen.github.io)
**Nintendo (NES) / Famicom** | [FCEUX](https://github.com/TASEmulators/fceux), [Nestopia](https://gitlab.com/jgemu/nestopia)*
**Nintendo 64** | [Mupen64Plus](https://mupen64plus.org)
**Nintendo DS** | [DeSmuME](https://github.com/TASEmulators/desmume)
**Nintendo GameCube** | [Dolphin](https://dolphin-emu.org)
**Odyssey²/Videopac+** | [O2EM](https://sourceforge.net/projects/o2em/)
**PC-FX** | [Mednafen](https://mednafen.github.io)
**SG-1000** | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX)
**Sega 32X** | [picodrive](https://github.com/notaz/picodrive)
**Sega CD / Mega CD** | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX)
**Sega Genesis / Mega Drive** | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX)
**Sega Master System** | [Genesis Plus GX](https://github.com/ekeeke/Genesis-Plus-GX)
**Sega Saturn** | [Mednafen](https://mednafen.github.io)
**Sony PlayStation** | [Mednafen](https://mednafen.github.io)
**Sony PSP** | [PPSSPP](https://github.com/hrydgard/ppsspp)
**Super Nintendo (SNES)** | [BSNES](https://github.com/bsnes-emu/bsnes), [Snes9x](https://github.com/snes9xgit/snes9x)*
**TurboGrafx-16/PC Engine/SuperGrafx** | [Mednafen](https://mednafen.github.io)
**TurboGrafx-CD/PC Engine CD** | [Mednafen](https://mednafen.github.io)
**Vectrex** | [VecXGL](https://github.com/james7780/VecXGL)
**Virtual Boy** | [Mednafen](https://mednafen.github.io)
**WonderSwan** | [Mednafen](https://mednafen.github.io)

\* Default core

### Automap Supported Controllers
* [[PlayStation 3 DualShock 3|User-guide:-DualShock-Controller-Pairing]]
* [[PlayStation 4 DualShock 4|User-guide:-DualShock-Controller-Pairing]]
* Nintendo Switch Pro Controller
* [[Nintendo Wiimote|User-guide:-Wiimote-and-Wii-U-Pro-pairing]]
* [[Nintendo Wii U Pro|User-guide:-Wiimote-and-Wii-U-Pro-pairing]]
* Xbox One S Wireless Controller
* Xbox 360 *(driver required)*
* SteelSeries Nimbus
* SteelSeries Stratus XL
* Horipad Ultimate
* Retro-Bit Official Sega Genesis/Sega Saturn Bluetooth Controller 8-Button Arcade Pad
* Logitech series (Dual Action, Rumblepad 2, Gamepad F310/F510/F710)\*
* Gravis GamePad Pro
* Sega Saturn USB
* PS3 Neo Geo Pad USB
* N64 Adaptoid

### Controllers Requiring Extra Effort
* Xbox One *(driver required)*
* 8Bitdo devices (get the [latest firmware](https://support.8bitdo.com/) and use Mode 1/Joystick Mode by holding the START button to power on)
* Steam Controller

\* If your Logitech controller has a switch on the back, it must be set to DirectInput (D).

**Additional help:**
* Logitech F710: https://web.archive.org/web/20130815061741/http://www.macgamepads.com/gamepads/f710/index.html
* Xbox 360 / Xbox One Controller Driver: https://github.com/360Controller/360Controller/releases - If you're using a wireless controller you will also need an XBox Wireless Receiver (for Windows).
* If using a Wiimote or Wii U Pro controller, please go to the Controller preferences, select "Add a Wiimote" from the Input box and follow the pairing directions.
* You can use Joypad Connect to connect your iPhone as a controller.

### Compiling from Source
It is also possible to compile OpenEmu from its source files. Don't worry, it's an easy process! To compile OpenEmu, please ensure that you are using the latest stable version of Xcode. You can follow [this guide](https://github.com/OpenEmu/OpenEmu/wiki/Compiling-From-Source-Guide) if you do not know how to compile OpenEmu.