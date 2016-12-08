Il est possible de jouer à deux joueurs avec deux GameBoy sur Recalbox. 2 méthodes pour y arriver 

# La méthode "no edit"
1. Allumer la recalbox
2. Une fois sous EmulationStation, selectionner la game boy
3. Dans la liste de jeux, se positionner sur le jeu voulu et appuyer sur SELECT
4. Sélectionner "Editer les données du jeu"
5. Emulateur: selectionner "libretro"/ Core selectionnez "TGBDUAL"/ Joueurs rentrez "2"
6. Sauvegarder
7. Lancer le jeu
8. Quand le jeu démarre, aller dans le menu de RetroArch en faisant "HotKey+B"
9. settings/configuration --> mettre "save configuration on" sur "ON"
10. toujours dans le menu de RetroArch, quick menu/Options/Mettre "GB link enable (restart)" sur "enable"
11. settings/configuration --> remettre "save configuration on" sur "OFF"


# L'ancienne méthode, à la dure
Editez le fichier [[recalbox.conf|recalbox.conf-(FR)]] pour remplacer l'émulateur GameBoy par `tgbdual`
```
# ------------ I - EMULATORS CHOICES ----------- #
## You can override the global configuration here
gb.core=tgbdual ;GameBoy
gb.ratio=custom
gbc.core=tgbdual ;GameBoyColor
gbc.ratio=custom
```

Enregistrez puis redémarrez proprement votre Recalbox.

Lancez un jeu GameBoy comme Ballon Kid par exemple. Ouvrez le menu Retroarch avec le bouton Hotkey et le bouton B. Changez les paramètres suivants:
```
Setting / Configuration / Save Configuration On Exit : ON
Quick menu / Core Options / GB Link Enable (restart) : enabled
Quick menu / Core Options / Screen placement (restart) : horizontal
Quick menu / Core Options / Switch player screens : normal ; joueur 1 à gauche et joueur 2 à droite
Quick menu / Core Options / Show player screens : both players
Settings / Video / Aspect Ratio Index : 20:9 (1:1 PAR) ; 100% conforme ratio GB
Quick menu / Restart Content
```
Vous pouvez remettre Save Configuration On Exit sur OFF après avoir redémarré le jeu.

Pensez que si votre TV n'est pas réglée en 16/9 - si le menu de Recalbox n'occupe pas l'intégralité de l'écran- alors le ratio ne sera pas bon.
Notez aussi que les jeux mono-joueurs vont aussi êtres doublés. Deux GB côte à côte, bien pour un duel de speed run, inutile sinon.
Pour éviter trop de manipulations, vous pouvez n'appliquer tous ces paramètres que sur GB ou que sur GBC.