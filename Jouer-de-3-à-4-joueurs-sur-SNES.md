Si vous souhaitez pouvoir profiter du multijoueur sur SNES, voici ce dont vous avez besoin:
Une manette par joueur, correctement configurées #jusqu'à 4 et pas 5
L'émulateur SNES 9x #trouver le temps de tester les autres émulateurs pour voir si il n'y a réellement que celui ci de compatible. 
> Digit : il est toujours disponible. Tu peux virer cette ligne

De quoi éditer le fichier recalbox.conf #penser à faire un petit lien vers un to-do recalbox.conf avec putty genre https://github.com/digitalLumberjack/recalbox-os/wiki/acc%C3%A8s-root-sur-Terminal--%28FR%29 mais avec le lien complet
> Digit : il y a toujours de quoi editer recalbox.conf :) donne plutôt en dessous un lien vers recalbox.conf genre : 

Referez-vous à la page [[recalbox.conf|recalbox.conf-(FR)]] pour editer recalbox.conf

Editez le fichier recalbox.conf pour remplacer l'émulateur SNES par `snes9x_next`
```
# ------------ I - EMULATORS CHOICES ----------- #
## You can override the global configuration here
snes.core=snes9x_next
## Here is the snes example
;snes.emulator=libretro #ligne périmée sur cette page: https://github.com/digitalLumberjack/recalbox-os/wiki/recalbox.conf-%28FR%29 et sur recalbox.conf.template
```

Editez le fichier retroarch.cfg. Si vous êtes sous windows, vous utiliserez winSCP. Sous "nom d'hote" vous indiquerez l'IP de votre Recalbox, disponible dans le menu pause/réseau. Nom d'utilisateur root et mot de passe recalboxroot. Le fichier retroarch.cfg se trouve dans le sous dossier etc.
> Digit : tu peux plutôt filer le lien de la page https://github.com/digitalLumberjack/recalbox-os/wiki/acces-via-WinSCP-%28FR%29

Trouvez la ligne
```
#input_libretro_device_p2 
```
et remplacez la par:
```
input_libretro_device_p2 = « 257 » 
```

Arrivé à ce stade, vous pouvez enregistrer et fermer tous les fichiers ouverts, puis redémarrer proprement votre Recalbox.

Lancez un jeux SNES -si ça ne fonctionne pas, vous avez raté une étape ou eu un problème avec l'édition du fichier recalbox.conf , vous allez devoir apprendre à utiliser PuTTy- comme Micro Machines par exemple. Ouvrez Retroarch avec le bouton Hotkey et le bouton B.
Setting / Configuration / Save Configuration On Exit : ON - vous pourrez le remettre à off après avoir redémarré le jeu si vous avez peur de faire une bêtise plus tard-
Setting / Input / User 2 Device Type / Multitap
Quick menu / Restart Content

> Digit : c'est pas ce que tu viens de faire manuellement ?


Et voila. Le jeu fonctionne, et vous êtes le roi de la soirée ! #trouver un wiki avec la liste des jeux 4/5 joueurs SNES