L'émulateur pour N64 est en phase beta. Certains jeux s'éxecutent parfaitement d'autres non. Il peut arriver 
que lorsque vous lancez un jeu vous ayez le son mais pas de vidéo. 

Voici une solution possible : 

 Appuyer sur F4 pour quitter emulationstation

 Appuyer sur ALT+F2 pour afficher la console de commande

 S’identifier avec l’utilisateur « root » et le mot de passe « recalboxroot »

 Entrer:  `cd ../recalbox/scripts` 

 Entrer:  `nano emulatorlauncher.sh`  pour éditer le fichier

 Trouver les lignes suivantes et y remplacer le « 4 » par un « 2 » :

` if [[ « $emulator » == « n64″ ]]; then`
`/recalbox/scripts/runcommand.sh 4 « SDL_VIDEO_GL_DRIVER=/usr/lib/libGLESv2.so mupen64plus –corel… `

Appuyer sur CTRL+X pour quitter l’éditeur puis sur « Y » pour sauvegarder les modifications

Entrer:  `reboot`  pour redémarrer le raspberry pi.