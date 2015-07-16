**recalboxOS** is an open source operating system. It's a linux based distribution, optimized for the ARM processor of the RaspberryPI.

## Buildroot
**recalboxOS** is compiled with buildroot.

Buildroot is a simple, efficient and easy-to-use tool to generate embedded Linux systems through cross-compilation. It compile all recalboxOS system and software from source, and create the archives that will be copied to your SD file at the installation.

It creates a minimal embedded linux system, corresponding exactly at what you want on your system.
This is why you have no package manager on recalboxOS, no compilator, no headers ect...

## Projects
**recalboxOS** is the main project, that aggregate the 3 sub-projects composing the system :

- **recalbox-buildroot** :
https://github.com/digitalLumberjack/recalbox-buildroot (branch unified)
The recalbox-buildroot project is the buildroot system. It create the whole linux os that will run on the recalbox.
You could compile this project, then copy output files to a manually formatted SD card to run the system on a raspberryPi. But there is a better way, called recalbox-rescue.

- **recalbox-rescue** :
https://github.com/digitalLumberjack/recalbox-rescue (branch dual)
Based on the awesome NOOBS from rpi team, the recalbox rescue allows you to easily install recalboxOS and have a rescue partition on your SD card. It's an other minimal OS, that will download recalboxOS, format your SD card, and install the system for you.
It will check if a new version is available from the net, before installing SD card version. 

- **recalbox-emulationstation** :
https://github.com/digitalLumberjack/recalbox-emulationstation/tree/recalbox-buildroot
Based on the Aloshi awesome emulationstation 2, the frontend has been a little modified to have ogg bg music, language selection, update support and controller configuration.

- **recalbox-configgen** :
https://github.com/digitalLumberjack/recalbox-configgen
The automatic emulator configuration tool.

If you want to go deeper, and learn how to compile and modify recalboxOS, jump to [[Compilation & Modifications|Compilation-&-Modifications-(EN)]]

## Partitions
The recalboxOS is set up to run on 3 partitions :
- The first partition of type FAT32, named BOOT, mounted on /boot on the system, contains all boot files
- The second partition of type EXT4, named root, mounted on / on the system, contains all the system
- The third partition of type FAT32, named SHARE, mounted on /recalbox/share on the system, contains all roms, bios, saves and screenshots.


## Emulators 
Here is the list of recalboxOS emulators with theirs systems : 
- **FBA** : - piFBA ported to raspberry pi by Squid (https://code.google.com/p/pifba/) and modified by digitalLumberjack (https://github.com/digitalLumberjack/pifba) / libretro-fba (https://github.com/libretro/libretro-fba)
- retroarch created by twinaphex (https://github.com/libretro/RetroArch)
- **Atari 2600** : libretro-stella (https://github.com/libretro/stella-libretro)
- **NES** :  libretro-fceu-next (https://github.com/libretro/fceu-next)
- **Game Boy/Game Boy color** : libretro-gambatte (https://github.com/libretro/gambatte-libretro)
- **Game Boy Advance** : libretro-gpsp (https://github.com/libretro/gpsp)
- **Super Nintendo** : libretro-pocketsnes (https://github.com/libretro/pocketsnes-libretro) / CATSFC-libretro (https://github.com/libretro/CATSFC-libretro) / snes9x-next (https://github.com/libretro/snes9x-next)
- **Master System** : libretro-picodrive (https://github.com/libretro/picodrive)
- **Megadrive (Genesis)** : libretro-picodrive (https://github.com/libretro/picodrive)
- **iMame4all** : libretro-imame4all (https://github.com/libretro/imame4all-libretro)
- **PCEngine/PCEngine CD** : libretro-beetle-pce-fast (https://github.com/libretro/beetle-pce-fast-libretro)
- **MSX1/2** : libretro-fmsx (https://github.com/libretro/fmsx-libretro)
- **Playstation** : libretro-pcsx-rearmed (https://github.com/libretro/pcsx_rearmed)
- **Sega SG1000** : libretro-genesis-plus-gx (https://github.com/libretro/Genesis-Plus-GX)
- **Sega CD** : libretro-picodrive (https://github.com/libretro/picodrive)
- **Sega 32x** : libretro-picodrive (https://github.com/libretro/picodrive)
- **Famicom Disk System** : libretro-nestopia (https://github.com/libretro/nestopia)
- **Virtual Boy** : TODO
