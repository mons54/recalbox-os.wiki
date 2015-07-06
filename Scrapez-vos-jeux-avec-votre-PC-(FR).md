Premièrement, Merci à  [NeB](http://blog.recalbox.com/forums/users/neb/) pour cet how-to!   
Vous trouverez le sujet de discussion sur le [forum](http://blog.recalbox.com/forums/topic/tuto-scraper-ses-jeux-depuis-son-pc-plus-efficacement/).   
<br><br>
Vous pouvez utiliser votre PC pour scrapper vos jeux . Cette méthode utilise les signatures hashes de vos roms et non les noms. Ainsi c'est beaucoup efficace et rapide.

Ce que vous avons besoin : 
- un ordinateur
- des binaires pré-compilés de votre système d'exploitation : https://github.com/sselph/scraper/releases

Ce How-to a été rédigé pour les PC sous windows. Il peut être adapté assez facilement pour mac ou linux.


**1ère étape :**

Si vous voulez scraper vos roms snes , créer un dossier nommé snes sur ton pc et ajoutez vos romes (format .smc ou zip). Ajoutez lui le fichier `scraper.exe` précédemment téléchargé. 
Maintenant vous êtes prêt à scrapper vos roms snes.

**2nde étape :**

Faire  shift+right click sur votre dossier snes et choisir  “ouvrir une invite de commande  ici” 
Une fois dans la fenêtre cmd.exe saisir  :   

`scraper.exe -image_path="~/.emulationstation/downloaded_images/SYSTEM_NAME" -no_thumb=true -max_width=375`   
<br>
(replacé “SYSTEM_NAME” par le nom de la console que vous voulez scraper snes, nes, mastersystem, etc...)   
Valider par l touche enter, et patientez ...
<br>
<br>
<br>
Si vous voulez scraper vos roms arcade (**MAME** or **FBA**) usez cette commande :

`scraper.exe -mame -mame_img "m,t,s" -image_path="~/.emulationstation/downloaded_images/mame_or_fba" -no_thumb=true -max_width=375` 
<br>  
(comme précédemment, remplacé  “mame_or_fba” pour mame ou fba)

**3ème étape :**

Bien, maintenant que vous avez vos romset et que les fichiers de scrap correspondre. Vous pouvez les copier sur votre recalbox.

Donc, allez votre recalbox, et rendez vous dans le dossier partagé  `system` sur le réseau , créer une dossier nommé  `backup_scrape` et coller les dossiers `downloaded_images` et `gamelists`
Maintenant vous pouvez suivre les instructions de ce [mini-how-to - section "sauvegade "](https://github.com/digitalLumberjack/recalbox-os/wiki/Sauvegardez-vos-donn%C3%A9es-de-scrape-%28FR%29).