### Overlays per game:

What you need :
- create the `overlays` folder + sub directory with the same name of the system
- add there your `.png`, a `romName.cfg` + `romName.zip.cfg`

**So here is the basic info through an example**

- System : mame
- Rom : double dragon (ddragon.zip)

Folder : /recalbox/share/overlays/**mame**  
Files :  
- /recalbox/share/overlays/mame/ddragon.zip.cfg :
```
input_overlay = "/recalbox/share/overlays/mame/ddragon.cfg"
```
- /recalbox/share/overlays/mame/**ddragon**.cfg :
```
overlays = "1"
overlay0_overlay = "ddragon.png"
overlay0_full_screen = "true"
overlay0_descs = "0"
```
So see the link : recalbox will look for `overlays/<system>/<rom.extension>.cfg` which itself refers to another .cfg (the file doesn't need to be named like the rom, up to you to customize the input_overlay parameter). Same goes for the overlay name.  

These are the very minimum requirements. You can of course add some custom retroarch parameters to `ddragon.zip.cfg`   
Most of times you'd force the viewports.  

### Overlays by system:

What you need :
- create the `overlays` folder  
- add there your `.png` + `systemName_overlay.cfg` inside `/recalbox/share/system/configs/retroarch/overlays` folder
- add your `systemName.cfg` inside `/recalbox/share/system/configs/retroarch` folder

**So here is the basic info through an example**

- System : psx

Folder : /recalbox/share/system/configs/retroarch  
File : /recalbox/share/system/configs/retroarch/**psx.cfg**  
```
input_overlay = "/recalbox/share/system/configs/retroarch/overlays/psx_overlay.cfg"
```

Folder : /recalbox/share/system/configs/retroarch/overlays  
Files : /recalbox/share/system/configs/retroarch/overlays/**psx_overlay.cfg** :  
```
overlays = "1"
overlay0_overlay = "psx.png"
overlay0_full_screen = "true"
overlay0_descs = "0"
```
So see the link : recalbox will look for `retroarch/<systemName>.cfg` which itself refers to another .cfg (the file doesn't need to be named like the `systemName_overlay`, up to you to customize the input_overlay parameter). Same goes for the overlay name.

These are the very minimum requirements. You can of course add some custom retroarch parameters to `psx_overlay.cfg`   
Most of times you'd force the viewports.

### Custom Viewports:  

So now that overlays per systems are defined, to correctly display the game inside the overlay, we'll set custom viewports for each system.   

Let's take the gamegear as example:   

- Define ratio in Emulationstation options on `custom`.    
`GAMES SETTINGS / GAME RATIO = CUSTOM`   

![ratio_custom](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/overlays/overlays_2.png)

- Start a gamegear game then open retroarch menu with `Hotkey+B`.  
- Enable option that allows to display overlays in retroarch menu. Go in menu `settings/onscreen_display/onscreen_overlay`, then set this option:   
`hide_overlay_in_menu = on` ->  `off`  
- Go in `settings/video` menu:  
    - define aspect ratio on `custom`
    - set `custom aspect ratio width` and `custom aspect ratio height` values to perfectly display game inside the overlay.   
    - note these 2 values.  

![custom_viewports](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/overlays/overlays_1.png)

- Exit the retroarch menu and the game **without save any settings**.   
- Edit file `/recalbox/share/system/configs/retroarch/gamegear.cfg` created before.   
    - add defined values from the previous step:   

    ```
    custom_viewport_width = "992"
    custom_viewport_height = "720"
    aspect_ratio_index = "22"
    ```

Our file contains these informations:   
```
input_overlay = "/recalbox/share/system/configs/retroarch/overlays/gamegear.cfg"
custom_viewport_width = "992"
custom_viewport_height = "720"
aspect_ratio_index = "22"
```

- Save your file and exit.   
- Start a game to test.   
- Have fun.   