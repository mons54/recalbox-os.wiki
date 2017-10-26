### Overlays par jeu:

Ce dont vous avez besoin :
- créez un répertoire `overlays` + un sous répertoire avec le même nom que le système
- ajoutez y vos `.png`, un `romName.cfg` + un `romName.zip.cfg`

**Voyons ensemble un exemple de base**

- Système : mame
- Rom : double dragon (ddragon.zip)

Répertoire : /recalbox/share/overlays/**mame**  
Fichiers :  
- /recalbox/share/overlays/mame/ddragon.zip.cfg :
```
input_overlay = /recalbox/share/overlays/mame/ddragon.cfg
```
- /recalbox/share/overlays/mame/**ddragon**.cfg :
```
overlays = 1
overlay0_overlay = ddragon.png
overlay0_full_screen = true
overlay0_descs = 0
```
Regardez attentivement le lien : Recalbox recherche un fichier `overlays/<system>/<rom.extension>.cfg` qui lui même fait référence à un autre fichier .cfg (ce second fichier n'a pas besoin d'être nommé comme la rom, libre à vous de personnaliser le paramètre input_overlay. Il en est de même pour le nom de l'overlay `.png`.  

Nous venons de voir les prérequis de base. Vous pouvez bien entendu ajouter des paramètres personnalisés dans le fichier `ddragon.zip.cfg`   
Bien souvent vous aurez à forcer les viewports.  


### Overlays par système:

Ce dont vous avez besoin :
- créez le répertoire `overlays`  
- ajoutez y vos `.png` + `systemName_overlay.cfg` dans le répertoire `/recalbox/share/system/configs/retroarch/overlays`  
- ajoutez votre `systemName.cfg` dans le répertoire `/recalbox/share/system/configs/retroarch`   

**Voyons ensemble un exemple de base**  


- Système : psx

Répertoire : /recalbox/share/system/configs/retroarch  
Fichier : /recalbox/share/system/configs/retroarch/**psx.cfg**  
```
input_overlay = /recalbox/share/system/configs/retroarch/overlays/psx_overlay.cfg
```

Répertoire : /recalbox/share/system/configs/retroarch/overlays  
Fichier : /recalbox/share/system/configs/retroarch/overlays/**psx_overlay.cfg** :  
```
overlays = 1
overlay0_overlay = psx.png
overlay0_full_screen = true
overlay0_descs = 0
```
Regardez attentivement le lien : Recalbox recherche un fichier `retroarch/<systemName>.cfg` qui lui même fait référence à un autre fichier .cfg (ce second fichier n'a pas besoin d'être nommé `systemName_overlay`, libre à vous de personnaliser le paramètre input_overlay. Il en est de même pour le nom de l'overlay `.png`.  

Nous venons de voir les prérequis de base. Vous pouvez bien entendu ajouter des paramètres personnalisés dans le fichier `psx_overlay.cfg`   
Bien souvent vous aurez à forcer les viewports.

### Viewports personnalisés:  

Une fois les overlays par système définis, afin de caler correctement l'image du jeu dans les overlays, nous allons voir comment définir des viewports personnalisés pour chaque système.   

Prenons l'exemple de la gamegear:   

- Définir dans les options de Emulationstation le ratio sur `custom`.    
`GAMES SETTINGS / GAME RATIO = CUSTOM`   
![ratio_custom](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/overlays/overlays_2.png)
- Lancer un jeu, puis ouvrir le menu retroarch avec `Hotkey+B`.  
- Activer l'option permettant d'afficher l'overlay dans le menu retroarch. Aller dans le menu `settings/onscreen_display/onscreen_overlay`, puis modifier l'option suivante:   
`hide_overlay_in_menu = on -> hide_overlay_in_menu = off`  
- Aller dans le menu `settings/video`:
    - définir l'aspect ratio sur `custom`
    - ajuster les valeurs de `custom aspect ratio width` et `custom aspect ratio height` pour caler l'image dans l'overlay.   
    - notez ces 2 valeurs.  
![custom_viewports](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/overlays/overlays_1.png)

- Quitter le menu retroarch ainsi que le jeu **sans rien sauvegarder**.   
- Editer le fichier `/recalbox/share/system/configs/retroarch/gamegear.cfg` préalablement créé.
    - ajouter les valeurs définies lors de l'étape précédente:   

    ```
    custom_viewport_width = 992
    custom_viewport_height = 720
    aspect_ratio_index = 22
    ```

Notre fichier contient donc les informations suivantes:   
```
input_overlay = "/recalbox/share/system/configs/retroarch/overlays/gamegear.cfg"
custom_viewport_width = 992
custom_viewport_height = 720
aspect_ratio_index = 22
```

- Sauvegarder et quitter.   
- Lancer un jeu pour contrôler et tester.   
- Have fun.   