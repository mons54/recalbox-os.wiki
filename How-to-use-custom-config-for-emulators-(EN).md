You have the possibility to create your custom configuration for each emulator on the recalbox.

### I - Retroarch
The retroarch configration can be created by hand, basing your configuration on the standard [retroarch.cfg](https://github.com/libretro/RetroArch/blob/master/retroarch.cfg) or edited in the retroarch gui menu. You will have to create a new configuration, and configure the new config file to be loaded for your emulator in [[recalbox.conf|recalbox.conf-(EN)]]

#### A - Using retroarch menu 

Let's say we want to create a special configuration file for the **neogeo** system.

**1)** Launch a game of the emulator you want to modify (neogeo here) 

**2)** Enter the retroarch menu (_hotkey_ + _b_)

**3)** modify every configuration you want

**4)** go back to the first retroarch menu, then do ***Save new config*** (the name of the configuration file will be something like _fba_libretro.cfg_, with the name of the core you are running)

**5)** [[Get a root access|Root-access-on-terminal-(EN)]] :  
modify the name of the config file for something more easier to recall  
`mv /recalbox/share/system/configs/retroarch/fba_libretro.cfg /recalbox/share/system/configs/retroarch/inputs/neogeo_custom.cfg`  

**6)** add the next line to [[recalbox.conf|recalbox.conf-(EN)]] :  
`neogeo.configfile=/recalbox/share/system/configs/retroarch/inputs/neogeo_custom.cfg`  


##### Inputs
For those who want to change the mapping of the buttons in the retroarch core :  

**1)** Enter the retroarch menu (_hotkey_ + _b_)

**2)** go to « Settings », then « Input user 1 binds »

**3)** modify the mapping according what you want, you'll may be need to plug a keyboard to finish the configuration  

**4)** go to the "Input hotkey binds" to modify the buttons for the retroarch specials functions

Then follow the instruction above from step 4

### II - piFBA