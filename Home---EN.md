# Welcome to the retrobox-os wiki!

## Presentation
**retroboxOS** is an operating system created for the raspberryPI, a mini computer based on ARM achitecture.
**retroboxOS** is the operating system of the retrobox, an out-of-the-box emulation console. See http://www.retrobox.fr for more informations.

**retroboxOS** uses many awesome existing components, like [EmulationStation2](https://github.com/Aloshi/EmulationStation) as frontend, [piFBA](https://github.com/digitalLumberjack/pifba) and [Retroarch](https://github.com/libretro/RetroArch) as emulators, [RaspberryPI NOOBS](https://github.com/raspberrypi/noobs) as installation/recovery system.

**retroboxOS** can be described in one word : EASY. We want to provide a very user friendly system. No file configuration, no ssh terminal. Install and play. The dark side of this, is we have to make some chose for you. For example, there is only one emulator per system, the one we thinks it's the best.



### FEATURES ###

- Supports Atari 2600, NES, Game Boy, Game Boy color, Game Boy Advance, Super Nintendo, Master System, Megadrive (Genesis), FBA (subset), iMame4all (subset), PCEngine, MSX1/2, PSX (experimental)
- Build with buildroot, so the root file system is only 100MB compressed.
- Rescue system based on NOOBS : reinstall directly from your sd card or get the last version from the net
- Online update
- Network access to rom folder, screenshots, saves.
- fat32 rom partition : compatible with all systems
- Controller configuration in the frontend : configure once, play everywhere.
- Background frontend music
- PS3 and Shanwan Bluetooth built-in support (plug a controller, unplug and play)
- French, English and Portugues, maybe other to come if you participate.
- Frontend based on Aloshi great EmulationStation2
- FBA optimized version with 4 player support

## Installation
You can install the retroboxOS on a fat32 formatted sd card. 
Use a card formater software from https://www.sdcard.org/downloads/formatter_4/ on Windows and MacOSX, or gparted on linux.

Download retroboxOS.zip from the last retroboxOS release at https://github.com/digitalLumberjack/retrobox-os/releases 

Now unzip the retroboxOS.zip file, and copy all unzipped files to your sd.

Then boot your RPi and install the retroboxOS !

## Manuals
### English
### Français


## retroboxOS detailled
More informations on retroboxOS here : [retroboxOS detailled]

## Compilation
Compilation and modifications informations here : [retroboxOS compilation]

## Bug reports && enhancements
Bug reports && enhancements informations here : [retroboxOS bugs]




