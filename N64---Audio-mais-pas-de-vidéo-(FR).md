L'émulateur N64 est encore en beta. Certains jeux marchent parfaitement, d'autres pas du tout. Lorsque vous lancez un jeu, il se peut que vous ayez du son mais pas de vidéo.

Solution possible:

* Appuyez sur F4 pour quitter Emulationstation
* Faites ALT+F2 pour afficher la ligne de commande
* Connectez-vous avec l'utilisateur "root" et le mot de passe "recalboxroot"
* Entrez les commandes suivantes :

````
    cd ../recalbox/scripts
    nano emulatorlauncher.sh
````

* Recherchez ces lignes et remplacez "4" par "2"

````
if [[ « $emulator » == « n64″ ]]; then /recalbox/scripts/runcommand.sh 4 << SDL_VIDEO_GL_DRIVER=/usr/lib/libGLESv2.so mupen64plus –corel...
````

* Faites CTRL+X puis Y pour quitter et sauvegarder
* Faites ``reboot`` pour redémarrer le raspberry