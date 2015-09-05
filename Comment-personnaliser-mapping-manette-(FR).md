Pour ceux qui veulent changer le mapping des boutons suivant les émulateurs du core retroarch:

**1)** lancer un jeu dudit émulateur,

**2)** dans le menu de retroarch (hotkey +b) aller dans « Settings », puis « Input user 1 binds »

**3)** reconfigurer les touches, pensez à avoir un clavier sous la main, car à un moment ca peut coincer, donc finir au clavier ("w" et "x" pour valider et revenir en arriere)

**4)** revenir au premier menu de retroarch et faire « Save new config » (normalement le nom de la confguration est fba_libretro.cfg)

**5)** se connecter en ssh a la recalbox, et faire :

modifier le nom du fichier de configuration pour quelques chose de plus parlant : ici émulateur neogeo  
`mv /recalbox/configs/retroarch/fba_libretro.cfg /recalbox/configs/retroarch/inputs/neogeo.cfg`  

**6)** modifier le fichier recalbox.conf en ajoutant la ligne suivante :  
`neogeo.configfile=/recalbox/configs/retroarch/inputs/neogeo.cfg`  

**7)** modifier le fichier neogeo.cfg  
`nano /recalbox/configs/retroarch/inputs/neogeo.cfg`  
  
et changer les valeurs de  

`input_enable_hotkey_btn`  
`input_load_state_btn`  
`input_save_state_btn`  
`input_exit_emulator_btn`  
`input_state_slot_increase_btn`  
`input_state_slot_decrease_btn`  
`input_screenshot_btn`  
`input_menu_toggle_btn`  
  
en concordance avec ce que vous voulez obtenir comme comportement