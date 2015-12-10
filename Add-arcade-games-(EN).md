You might wonder why it is so difficult to add arcade games compared to console games. 

It's just that it's so easy to add console games that you lost all the courage to make any effort in order to make a game work.

Now that it's said, what you must know is mame based emulators are compatible with rom in a particular version.
If you have a mame emulator in 3.1 version, it will run roms in their 3.1 version.

In order to verify the roms your have, you can use clrmamepro, and use the [[clrmamepro tutorial|Check-your-roms-version-with-clrmamepro-(EN)]]

Or you can read the [[Easy Arcade on Recalbox]] page which will guide you through the most easy configuration for arcade games on recalbox

### Let's present the different way to emulate arcade games on the recalbox : 

> You have 3 systems in EmulationStation (mame, fba, fba libretro) and one "fake" system Neogeo. With 4 usable emulators cores in the last version of Recalbox. You can chose the core you want to use in [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28EN%29)

If you want to gain time, you can find here a list of the most important mame games and their working status on mame and fba_libretro :
[BestArcade4Recalbox-3.3.0b16_v1.1](https://docs.google.com/spreadsheets/d/1F5tBguhRxpj1AQcnDWF6AVSx4av_Gm3cDQedQB7IECk/edit#gid=131171669&vpid=A179)

#### piFBA
_Recalbox (all versions)_
*    pifba is the most powerful arcade emulator on recalbox.  
*    It uses the FBA romset version : **FBA 0.2.96.71** which is based on MAME 0.114 (April 2007)
 * Size : 3.62GB
 * Romsets emulated : 684 (no clones in this)
*    You can find the list of compatible games in your recalbox at [/recalbox/share/roms/fba/clrmamepro/piFBA_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba/clrmamepro/piFBA_gamelist.txt)
*    You can find the .dat file with rom checksum for clrmamepro at [/recalbox/share/roms/fba/clrmamepro/fba_029671_od_release_10_working_roms.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba/clrmamepro/fba_029671_od_release_10_working_roms.dat)

####imame4all
_Recalbox (all versions)_
*    imame4all is recommended for older games that does not run in piFBA
*    It uses the mame romset version : **0.37b5** (July 2000)
 * Size : 8.09GB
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
_Recalbox (v3.3.0-beta-11)_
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
*    You can find the .dat file with rom checksum for clrmamepro at [/recalbox/recalbox-os/master/wiki/dat/mame2003.dat](https://raw.githubusercontent.com/recalbox/recalbox-os/master/wiki/dat/mame2003.dat)

####libretro FBA  
*    libretro FBA is a libretro version of FBA. It brings new games compatibility and is only available on RPI2. For exemple, it's the only one can lauch capcom [CPSIII](https://en.wikipedia.org/wiki/CP_System_III#List_of_games) games.

_Recalbox (v3.2.11)_
*    It uses the FBA romset version : *FBA 0.2.97.30** which is based on MAME 0.154 (Jul 2014)
 * Size : 9.15GB
 * Romsets emulated : 3 369 (includes clones etc...)
 * Active Sets 3369/3369
 * ·Parents 710/710
 * ·Clones 2146/2146
 * ·Others 508/508
 * ·BIOS 5/5  
*    You can find the list of compatible games in your recalbox at  [/recalbox/board/recalbox/share/roms/fba_libretro/fba_libretro_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba_libretro/fba_libretro_gamelist.txt)
*    You can find the .dat file with rom checksum for clrmamepro at [/recalbox/share/roms/fba_libretro/clrmamepro/imame4all.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba_libretro/clrmamepro/fbalibretro.dat)

_Recalbox (v3.3.0-beta-07)_
*    It uses the FBA romset version : *FBA 0.2.97.36* which is based on MAME 0.161(April 2015)
 * Romsets emulated : 3 743 (includes clones etc...)
 * Active Sets 3743/3743
 * ·Parents 802/802
 * ·Clones 2408/2408
 * ·Others 533/533
 * ·BIOS 6/6  

_Recalbox (v3.3.0-beta-15)_
*    It uses the FBA romset version : *FBA 0.2.97.37*
*    You can find the changelog at [fbalpha changelog](http://www.fbalpha.com/view/227/)
*    You can find the list of compatible games in your recalbox at [/libretro/libretro-fba/blob/master/gamelist.txt](https://github.com/libretro/libretro-fba/blob/master/gamelist.txt)
*    You can find the .dat file with rom checksum for clrmamepro at [/recalbox/recalbox-os/master/wiki/dat/fba_0.2.97.37.dat](https://raw.githubusercontent.com/recalbox/recalbox-os/master/wiki/dat/fba_0.2.97.37.dat)


##### Neogeo system    
> the Neogeo  system is not an emulator itself. You need to configure the core to use, in [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28EN%29). This system allows you to visually separate the NeoGeo games, to the other arcade games.