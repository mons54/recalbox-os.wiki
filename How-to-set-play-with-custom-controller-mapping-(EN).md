For those who want to change the mapping of the buttons in the retroarch core :  

**1)** Launch a game of the emulator you want to modify the mapping

**2)** in retroarch menu (hotkey + b) go to « Settings », then « Input user 1 binds »

**3)** modify the mapping according what you want, you'll may be need to plug a keyboard to finish the configuration  

**4)** go to the "Input hotkey binds" to modify the buttons for the retroarch fonction

**5)** go back to the first retroarch menu, then do « Save new config » (the name of the configuration will be something like fba_libretro.cfg)

**6)** connect to the recalbox with ssh :

modify the name of the config file for something more easier to recall  
`mv /recalbox/configs/retroarch/fba_libretro.cfg /recalbox/configs/retroarch/inputs/neogeo.cfg`  

**7)** add the next line to recalbox.conf :  
`neogeo.configfile=/recalbox/configs/retroarch/inputs/neogeo.cfg`  

