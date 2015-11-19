You might wonder why it is so difficult to add arcade games compared to console games. 

It's just that it's so easy to add console games that you lost all the courage to make any effort in order to make a game work.

Now that it's said, what you must know is mame based emulators are compatible with rom in a particular version.
If you have a mame emulator in 3.1 version, it will run roms in their 3.1 version.

In order to verify the roms your have, you can use clrmamepro, and use the [[clrmamepro tutorial|Check-your-roms-version-with-clrmamepro-(EN)]]

### Let's present the different way to emulate arcade games on the recalbox : 
#### piFBA
*    pifba is the most powerful arcade emulator on recalbox.  
*    It uses the FBA romset version : **FBA 0.2.96.71** which is based on MAME 0.114 (April 2007)
 * Size : 3.62GB
 * Romsets emulated : 684 (no clones in this)
*    You can find the list of compatible games in your recalbox at [/recalbox/share/roms/fba/clrmamepro/piFBA_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba/clrmamepro/piFBA_gamelist.txt)
*    You can find the .dat file with rom checksum for clrmamepro at [/recalbox/share/roms/fba/clrmamepro/fba_029671_od_release_10_working_roms.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba/clrmamepro/fba_029671_od_release_10_working_roms.dat)

####imame4all
*    imame4all is recommended for older games that does not run in piFBA
*    It uses the mame romset version : **0.37b5** (July 2000)
 * Size : 1.86GB
 * Romsets emulated : 2 270 (includes clones etc...)
 * Active Sets 2241/2241
 * ·Parents 560/560
 * ·Clones 990/990
 * ·Others 690/690
 * ·BIOS 1/1
 * _(If one game doesn't work on romset 0.37b5, you can try the romset mame 0.81 version)_
*    You can find the list of compatible games in your recalbox at  [/recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all_gamelist.txt)
*    You can find the .dat file with rom checksum for clrmamepro at [/recalbox/share/roms/mame/clrmamepro/imame4all.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all.dat)

####lr-mame2003
*    lr-mame2003 is more recent mame emulator than imame4all. It brings new games compatibility and is only available on RPI2
*    It uses the mame romset version : **0.78** (December 2003)
 * Size : 1.86GB
 * Romsets emulated : 4 705 (includes clones etc...)
 * Active Sets 4705/4705
 * ·Parents 1042/1042
 * ·Clones 2039/2039
 * ·Others 1624/1624
 * ·BIOS 1/1
*    You can find the list of compatible games in your recalbox at _(coming soon)_
*    You can find the .dat file with rom checksum for clrmamepro at _(coming soon)_

####libretro FBA  
*    libretro FBA is a libretro version of FBA. It brings new games compatibility and is only available on RPI2.  
*    You can find the list of compatible games in your recalbox at  [/recalbox/board/recalbox/share/roms/fba_libretro/fba_libretro_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba_libretro/fba_libretro_gamelist.txt)
*    You can find the .dat file with rom checksum for clrmamepro at [/recalbox/share/roms/fba_libretro/clrmamepro/imame4all.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba_libretro/clrmamepro/fbalibretro.dat)  


##### for 3.2.11  

*    It uses the FBA romset version : *FBA 0.2.97.30** which is based on MAME 0.154 (Jul 2014)
 * Size : 9.15GB
 * Romsets emulated : 3 369 (includes clones etc...)
 * Active Sets 3369/3369
 * ·Parents 710/710
 * ·Clones 2146/2146
 * ·Others 508/508
 * ·BIOS 5/5  

##### for 3.3.0    

*    It uses the FBA romset version : *FBA 0.2.97.36* which is based on MAME 0.161

