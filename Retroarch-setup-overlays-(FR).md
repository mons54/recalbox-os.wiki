### Overlays par jeux:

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


### Overlays by system:

Ce dont vous avez besoin :
- créez le répertoire `overlays`  
- ajoutez y vos `.png` + `systemName_overlay.zip.cfg` dans le répertoire `/recalbox.local/share/system/configs/retroarch/overlays`  
- ajoutez votre `systemName.cfg` dans le répertoire `/recalbox.local/share/system/configs/retroarch`   

**Voyons ensemble un exemple de base**  


- Système : psx

Répertoire : /recalbox.local/share/system/configs/retroarch  
Fichier : /recalbox.local/share/system/configs/retroarch/**psx.cfg**  
```
input_overlay = /recalbox.local/share/system/configs/retroarch/overlays/psx_overlay.cfg
```

Répertoire : /recalbox.local/share/system/configs/retroarch/overlays  
Fichier : /recalbox.local/share/system/configs/retroarch/overlays/**psx_overlay.cfg** :  
```
overlays = 1
overlay0_overlay = psx.png
overlay0_full_screen = true
overlay0_descs = 0
```
Regardez attentivement le lien : Recalbox recherche un fichier `retroarch/<systemName>.cfg` qui lui même fait référence à un autre fichier .cfg (ce second fichier n'a pas besoin d'être nommé `systemName_overlay`, libre à vous de personnaliser le paramètre input_overlay. Il en est de même pour le nom de l'overlay `.png`.  

Nous venons de voir les prérequis de base. Vous pouvez bien entendu ajouter des paramètres personnalisés dans le fichier `psx_overlay.cfg`   
Bien souvent vous aurez à forcer les viewports.