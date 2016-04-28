# Etapes
* Se connecter en SSH à votre Recalbox
* Se rendre dans le dossier d'EmulationStation dans le répertoire share_init directory > `cd /recalbox/share_init/system/.emulationstation`
* Stopper EmulationStation > `/etc/init.d/S31emulationstation stop`
* Editer the `es_system.cfg` file > `nano es_system.cf`
* Dans se fichier, vous trouverez toutes les entrées de consoles que Recalbox supporte. Changer juste l'ordre des entrées telles que vous souhaitez les voir apparaître dans EmulationStation
* Savegardez vos modification
* Démarrer EmulationStation > `/etc/init.d/S31emulationstation start`
* Done !

# Remarks
Malheureusement, ce n'est pas possible à l'heure actuelle de rendre l'entrée "Favorites" en première position.