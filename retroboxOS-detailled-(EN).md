# retroboxOS detailled

retroboxOS is an open source operating system. It's a linux based distribution, optimized for the ARM processor of the RaspberryPI. 

## Buildroot
retroboxOS is compiled with buildroot.

Buildroot is a simple, efficient and easy-to-use tool to generate embedded Linux systems through cross-compilation. It compile all retroboxOS system and software from source, and create the archives that will be copied to your SD file at the installation.

It creates a minimal embedded linux system, corresponding exactly at what you want on your system.
This is why you have no package manager on retroboxOS, no compilator, no headers ect...

## Projects
retroboxOS is the main project, that aggregate the 3 sub-projects composing the system :

- **retrobox-buildroot** : 
https://github.com/digitalLumberjack/retrobox-buildroot (branch retrobox)  
The retrobox-buildroot project is the buildroot system. It create the whole linux os that will run on the retrobox.
You could compile this project, then copy output files to a manually formatted SD card to run the system on a raspberryPi. But there is a better way, called retrobox-rescue.

- **retrobox-rescue** : 
https://github.com/digitalLumberjack/retrobox-rescue (branch retrobox)  
Based on the awesome NOOBS from rpi team, the retrobox rescue allows you to easily install retroboxOS and have a rescue partition, allowing reinstallation of the system.  
If you wire an ethernet cable, it will check if a new version is available from the net, before installing SD card version.  
When you compile this project, it will create a bunch of files that you will have to copy on your SD card, formatted in FAT32. To those files you will have to add created archives from the compilation of retrobox-buildroot.  
Don't forget there is a script that can do that for you : See [[Compilation & Modifications|Compilation-&-Modifications-(EN)]]

- **retrobox-emulationstation** : 
https://github.com/digitalLumberjack/retrobox-emulationstation/tree/retrobox-buildroot  
Based on the Aloshi awesome emulationstation 2, the frontend has been a little modified to have ogg bg music, language selection, update support and controller configuration.


If you want to go deeper, and learn how to compile and modify retroboxOS, jump to [[Compilation & Modifications|Compilation-&-Modifications-(EN)]]