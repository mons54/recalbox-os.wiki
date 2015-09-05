For those who want to change the mapping of the buttons in the retroarch core :  

**1)** Launch a game of the emulator you want to modify the mapping

**2)** in retroarch menu (hotkey + b) go to « Settings », then « Input user 1 binds »

**3)** modify the mapping according what you want, you'll may be need to plug a keyboard to finish the configuration  

**4)** go back to the first retroarch menu, then do « Save new config » (the name of the configuration will be something like fba_libretro.cfg)

**5)** connect to the recalbox with ssh :

modify the name of the config file for something more easier to recall  
`mv /recalbox/configs/retroarch/fba_libretro.cfg /recalbox/configs/retroarch/inputs/neogeo.cfg`  

**6)** add the next line to recalbox.conf :  
`neogeo.configfile=/recalbox/configs/retroarch/inputs/neogeo.cfg`  

**7)** modify the neogeo.cfg file   
`nano /recalbox/configs/retroarch/inputs/neogeo.cfg`  
  
and change the value of   

`input_enable_hotkey_btn`  
`input_load_state_btn`  
`input_save_state_btn`  
`input_exit_emulator_btn`  
`input_state_slot_increase_btn`  
`input_state_slot_decrease_btn`  
`input_screenshot_btn`  
`input_menu_toggle_btn`  
  
according what you want as behavior of your buttons