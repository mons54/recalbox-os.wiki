You might wonder why it is so difficult to add arcade games compared to console games. 

It's just that it's so easy to add console games that you lost all the courage to make any effort in order to make a game work.

Now that it's said, what you must know is mame based emulators are compatible with rom in a particular version.
If you have a mame emulator in 3.1 version, it will run roms in their 3.1 version.

In order to verify the roms your have, you can use clrmamepro, and use the [[clrmamepro tutorial|Check-your-roms-version-with-clrmamepro-(EN)]]

### Let's present the different way to emulate arcade games on the recalbox : 
* ####piFBA  
 * pifba is the most powerful arcade emulator on recalbox.  
 * It uses the FBA romset version : **029671**
 * You can find the list of compatible games in your recalbox at [/recalbox/share/roms/fba/clrmamepro/piFBA_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba/clrmamepro/piFBA_gamelist.txt)
 * You can find the .dat file with rom checksum for clrmamepro at [/recalbox/share/roms/fba/clrmamepro/fba_029671_od_release_10_working_roms.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba/clrmamepro/fba_029671_od_release_10_working_roms.dat)

* ####imame4all
 * imame4all is recommended for older games that does not run in piFBA
 * It uses the mame romset **v0.37b5**
 * You can find the list of compatible games in your recalbox at  [/recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all_gamelist.txt)
 * You can find the .dat file with rom checksum for clrmamepro at [/recalbox/share/roms/mame/clrmamepro/imame4all.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all.dat)

* ####libretro FBA
 * libretro FBA is a libretro version of FBA. It brings new games compatibility and is only available on RPI2.
 * It uses the FBA romset **v0.2.97.35**
 * You can find the list of compatible games in your recalbox at  [/recalbox/board/recalbox/share/roms/fba_libretro/fba_libretro_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba_libretro/fba_libretro_gamelist.txt)
 * I don't have a .dat file for this rom set version, feel free to add it.