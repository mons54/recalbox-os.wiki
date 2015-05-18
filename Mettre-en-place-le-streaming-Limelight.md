* Parcourir le réseau pour trouver le partage "limelight" sur la recalbox
* Télécharger la VM Java Oracle à cette adresse : [JDK 8 pour ARM](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-arm-downloads-2187472.html)
* Décompresser le contenu du dossier jdk* (* correspond à la version de la VM) de l'archive dans le dossier java
* Modifier le fichier "limelight.conf"
 * host = l'adresse IP ou le nom du PC qui stream
 * app = L'application qui sera streamer
 * resolution = 720 ou 1080 suivant la résolution souhaitée
 * fps = 30 ou 60 suivant la vitesse d'affichage souhaitée
* Renommer le fichier ./Limelight.sh.rename en ./Limelight.sh
* Se connecter en terminal sur la recalbox
 * Parcourir le chemin jusqu'au dossier /recalbox/share/roms/limelight (cd /recalbox/share/roms/limelight)
 * Télécharger limelight (./Limelight.sh update)
 * Appairer votre recalbox avec votre PC (./Limelight.sh pair) : un code apparaît, il faut le saisir sur le PC
 * Mapper un pad (./Limelight.sh map /dev/input/event* * étant le numéro du pad) : suivre les instructions à l'écran
* Recalbox est configuré, il devrait être possible de lancer le stream depuis emulationstation