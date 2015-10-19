Si vous souhaitez pouvoir profiter du multijoueur sur SNES, voici ce dont vous avez besoin:
Une manette par joueur, correctement configurées #jusqu'à 4 et pas 5
L'émulateur SNES 9x

De quoi éditer le fichier [[recalbox.conf|recalbox.conf-(FR)]]

Editez le fichier recalbox.conf pour remplacer l'émulateur SNES par `snes9x_next`
```
# ------------ I - EMULATORS CHOICES ----------- #
## You can override the global configuration here
**snes.core=snes9x_next**
```

Enregistrez puis redémarrer proprement votre Recalbox.

Lancez un jeux SNES comme Micro Machines par exemple. Ouvrez Retroarch avec le bouton Hotkey et le bouton B. Changez les paramètres suivants:
Setting / Configuration / Save Configuration On Exit : ON - vous pourrez le remettre à off après avoir redémarré le jeu si vous avez peur de faire une bêtise plus tard-
Setting / Input / User 2 Device Type / Multitap
Quick menu / Restart Content

Et voila. Le jeu fonctionne, et vous êtes le roi de la soirée ! 