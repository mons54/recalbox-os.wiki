Si vous souhaitez pouvoir profiter du multijoueur sur SNES, voici ce dont vous avez besoin:
Une manette par joueur, correctement configurées #jusqu'à 4 et pas 5
L'émulateur SNES 9x #trouver le temps de tester les autres émulateurs pour voir si il n'y a réellement que celui ci de compatible.
De quoi éditer le fichier recalbox.conf #penser à faire un petit lien vers un to-do recalbox.conf avec putty genre https://github.com/digitalLumberjack/recalbox-os/wiki/acc%C3%A8s-root-sur-Terminal--%28FR%29 mais avec le lien complet

Editez le fichier recalbox.conf pour changer l'émulateur
# ------------ I - EMULATORS CHOICES ----------- #
## You can override the global configuration here
snes.core=snes9x_next
## Here is the snes example
;snes.emulator=libretro #ligne périmée sur cette page: https://github.com/digitalLumberjack/recalbox-os/wiki/recalbox.conf-%28FR%29 et sur recalbox.conf.template

Editez le fichier retroarch.cfg. Si vous êtes sous windows, vous utiliserez winSCP. Sous "nom d'hote" vous indiquerez l'IP de votre Recalbox, disponible dans le menu pause/réseau. Nom d'utilisateur root et mot de passe recalboxroot. Le fichier retroarch.cfg se trouve dans le sous dossier etc.
Trouvez la ligne
#input_libretro_device_p2 
et remplacez la par:
input_libretro_device_p2 = « 257 » 

Arrivé à ce stade, vous pouvez enregistrer et fermer tous les fichiers ouverts, puis redémarrer proprement votre Recalbox.

Lancez un jeux SNES -si ça ne fonctionne pas, vous avez raté une étape ou eu un problème avec l'édition du fichier recalbox.conf , vous allez devoir apprendre à utiliser PuTTy- comme Micro Machines par exemple. Ouvrez Retroarch avec le bouton Hotkey et le bouton B.
Setting > General Setting > Configuration Save On Exit : ON - vous pourrez le remettre à off après avoir redémarré le jeu si vous avez peur de faire une bêtise plus tard-
Setting > Input Setting > User 2 Device Type > Multitap
Quick machin > redémarer le jeu #ces adresses ne sont pas les bonnes, éditer la méthode après avoir allumé la TV pour mettre les bons trucs

Et voila. Le jeu fonctionne, et vous êtes le roi de la soirée ! #trouver un wiki avec la liste des jeux 4/5 joueurs SNES