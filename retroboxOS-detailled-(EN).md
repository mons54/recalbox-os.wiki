**retroboxOS** is an open source operating system. It's a linux based distribution, optimized for the ARM processor of the RaspberryPI. 

## Buildroot
**retroboxOS** is compiled with buildroot.

Buildroot is a simple, efficient and easy-to-use tool to generate embedded Linux systems through cross-compilation. It compile all retroboxOS system and software from source, and create the archives that will be copied to your SD file at the installation.

It creates a minimal embedded linux system, corresponding exactly at what you want on your system.
This is why you have no package manager on retroboxOS, no compilator, no headers ect...

## Projects
**retroboxOS** is the main project, that aggregate the 3 sub-projects composing the system :

- **retrobox-buildroot** : 
https://github.com/digitalLumberjack/retrobox-buildroot (branch retrobox)  
The retrobox-buildroot project is the buildroot system. It create the whole linux os that will run on the retrobox.
You could compile this project, then copy output files to a manually formatted SD card to run the system on a raspberryPi. But there is a better way, called retrobox-rescue.

- **retrobox-rescue** : 
https://github.com/digitalLumberjack/retrobox-rescue (branch retrobox)  
Based on the awesome NOOBS from rpi team, the retrobox rescue allows you to easily install retroboxOS and have a rescue partition on your SD card. It's an other minimal OS, that will download retroboxOS, format your SD card, and install the system for you.  
It will check if a new version is available from the net, before installing SD card version. 

- **retrobox-emulationstation** : 
https://github.com/digitalLumberjack/retrobox-emulationstation/tree/retrobox-buildroot  
Based on the Aloshi awesome emulationstation 2, the frontend has been a little modified to have ogg bg music, language selection, update support and controller configuration.

If you want to go deeper, and learn how to compile and modify retroboxOS, jump to [[Compilation & Modifications|Compilation-&-Modifications-(EN)]]

## Partitions
The retroboxOS is set up to run on 3 partitions : 
- The first partition of type FAT32, named BOOT, mounted on /boot on the system, contains all boot files
- The second partition of type EXT4, named root, mounted on / on the system, contains all the system
- The third partition of type FAT32, named SHARE, mounted on /retrobox/share on the system, contains all roms, bios, saves and screenshots.

