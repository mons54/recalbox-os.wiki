piFBA, libretro_fba and iMame4all accept all different roms versions.

In order to know if your roms are compatible, you can use clrmamepro. 

This software will use a .dat file that contains roms informations for a given version, and check if your roms correspond. It uses crc on all files in .zip archives, and will tell you what are missing or not corresponding files.

First get the .dat file corresponding the emulator you want to use :
* piFBA : https://raw.githubusercontent.com/digitalLumberjack/recalbox-os/master/wiki/dat/fba_029671_od_release_10_working_roms.dat
* iMame4All : https://raw.githubusercontent.com/digitalLumberjack/recalbox-os/master/wiki/dat/imame4all.dat

Then download and install clrmamepro at http://mamedev.emulab.it/clrmamepro/ (works in wine) and load your .dat file in the **Profiler** section.

Go in **Settings** and set the rom path to your roms directory.

Finally, use the **Scanner** to scan your roms directory, and check the logs to see missing files.