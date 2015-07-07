#recalbox 3.2.0
#Notice v1

![](http://blog.recalbox.com/wp-content/uploads/2015/01/retrobox-etiquette.png)

http://www.recalbox.fr

Introduction
- I - Première utilisation
- II - Les manettes
 - A - Présentation
 - B - Recharge
 - C - Synchronisation
 - D - Ajouter une manette USB
 - E - Mapping des boutons
 - F - La manette est déréglée !
 - G - Boutons sur GPIO
 - H - Manettes Nes originale
- III - EmulationStation
- IV - Pendant le jeu
 - A - Sauvegarde
 - B - Commandes spéciales
- V - Mises à jour
- VI - Fonctionnalités réseau
 - A - Ajouter ses propres jeux
 - B - Captures d’écran
 - C - Faire une copie de ses sauvegardes
- VI - La triche !
- VIII - Problèmes
 - A - Problèmes avec la manette :
 - B - Autres problèmes
 - C - Ma recalbox ne fonctionne plus
 - D - Accès ROOT
- IX - recalbox.conf



### Introduction
La recalbox est un système permettant de retrouver le plaisir de jouer aux jeux retro old school, de façon simple et conviviale.

Elle tourne sur un mini-ordinateur appelé Raspberry Pi, et utilise un ensemble d’émulateurs optimisés pour ce dernier.

### I - Première utilisation
Le package de la recalbox contient les éléments suivant :
- La recalbox
- Un câble HDMI
- Un câble d’alimentation micro-USB
- Un adaptateur secteur USB 2 ports
- Un câble USB -> mini USB avec deux ports USB
- Deux manettes sans fil
- Un adaptateur microSD -> SD

Lorsque vous voulez connecter la recalbox sur un téléviseur, reliez tout d’abord la recalbox avec la télévision à l’aide du câble HDMI.

Pour allumer la recalbox, il vous reste à brancher son alimentation : prenez le câble micro-USB et branchez le port USB sur l'un des ports de l’adaptateur secteur, et le port micro-USB sur la recalbox.
Pour l'éteindre, appuyez sur le bouton de la manette et choisissez “Quitter” et “Éteindre le système”
Vous pouvez ensuite débrancher l’alimentation dès que l’écran est en veille.

### II - Les manettes
La recalbox est fournie avec deux manettes sans fil.

#### A - Présentation
Les manettes fournies sont des manettes 10 boutons type DualShock 3.
Les manettes se rechargent directement sur le secteur. Ne les branchez sur la recalbox que pour les synchroniser. Ne les branchez pas sur votre PC, sur votre PS3 ou sur tout autre périphérique. Ceci entraînerait une désynchronisation de la manette.

#### B - Recharge
Les manettes se rechargent directement sur le secteur. Branchez l'un des deux embouts USB du câble USB sur le chargeur secteur, et le mini USB sur la manette. Les 4 LEDs de la manette clignotent lentement lorsqu’elle se recharge, et sont fixes lorsque la manette est entièrement rechargée.

#### C - Synchronisation
Pour resynchroniser une manette à la recalbox, branchez les deux embouts USB du câble USB sur deux ports USB de la recalbox, et branchez la manette sur l’autre extrémité du câble.
Lorsque la manette clignote lentement, attendez 10 secondes, débranchez la manette, et appuyez sur le bouton HOME.

#### D - Ajouter une manette USB
Il est possible d’ajouter une manette ou un stick arcade en USB sur la recalbox.

La plupart des modèles sont compatibles. Pour cela, après avoir branché votre manette ou stick USB, utilisez une manette recalbox afin d'appuyer sur START, puis allez dans le menu “Configurer les manettes” et sélectionnez “Configurer une manette”.


Comme indiqué, maintenez ensuite un bouton de la manette à configurer, et configurez les touches indiquées une à une.

Le nom des touches est basé sur les boutons de la Super Nintendo : 
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/snes-controller.jpg)

 

De retour à l'écran de configuration des manettes, sélectionnez dans la liste une manette pour le joueur 1 et/ou le joueur 2, et c’est terminé, les émulateurs sont configurés !


#### E - Mapping des boutons
Nous avons essayé de faire correspondre au maximum les boutons de la manette recalbox avec ceux des manettes originales des consoles. Par exemple pour la Super Nintendo, qui possède 6 boutons plus START et SELECT, les quatre boutons frontaux de la manette correspondent parfaitement aux boutons de la manette originale, L et R sont utilisés pour les gâchettes.

Pour les manettes à deux boutons (nes, master system, pc engine, etc…), ce sont les boutons A et B qui sont utilisés. 

#### F - La manette est déréglée !
Si vous avez totalement déréglé la manette, vous pouvez brancher un clavier USB sur la recalbox et appuyer sur Entrée pour accéder au menu, puis sur S pour entrer dans un menu. Vous pouvez donc reconfigurer la manette de la sorte.

#### G - Boutons sur GPIO
Vous pouvez connecter vos boutons et joysticks arcade directement sur les GPIO du Raspberry Pi.
Activez les Manettes GPIO dans le menu de configuration des manettes et branchez vos boutons en suivant ce schéma : 

![](https://github.com/DigitalLumberjack/mk_arcade_joystick_rpi/raw/master/wiki/images/mk_joystick_arcade_GPIOsb+.png)

Plus d'infos sur https://github.com/DigitalLumberjack/mk_arcade_joystick_rpi

#### H - Manettes NES Original
![](http://jumn.hd.free.fr/upload/upload/manette%20nes.jpg)

Vous pouvez connecter vos manettes de Nes d’origine directement sur les GPIO du Raspberry Pi.
Activer les drivers gamecon_gpio_rpi dans le fichier de configuration recalbox.conf section « E – GPIO Controllers » comme suis, et branchez vos fiches d’origine de nes en suivant ce schéma :

__SCHÉMA Port NES/ Raspberry REV B GPIO__
![](http://jumn.hd.free.fr/upload/upload/gpio.jpg)

__recalbox.conf__

```
##gamecon controllers
##enable gamecon controllers,
enable_gamecon=1
##gamecon_args
gamecon_args=map=0,0,2,2
```




Reboot & Enjoy

(une configuration des manettes par l’utilitaire de la Recalbox peu être nécessaire)


### III - EmulationStation

Lorsque vous allumez la recalbox, vous accédez au front end EmulationStation qui vous permet de lancer vos jeux, de régler certaines options ou de mettre à jour la recalbox.

Le premier écran est celui des Systèmes : 
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/emulationstation.jpg)


Il liste les consoles et systèmes disponibles. 


Chaque système propose une liste de jeux ou d’outils que vous pouvez lancer en appuyant sur la touche A.



Une fois le jeu lancé, reportez-vous à la section *Pendant le jeu* pour connaître les options disponibles.
Pour l'éteindre, appuyez sur le bouton de la manette et choisissez “Quitter” et “Éteindre le système”.




Les commandes du front end :

A -> Sélectionner  
B -> Retour  
START -> Menu  
SELECT -> Options  
R -> Page suivante   
L -> Page précédente 


### IV - Pendant le jeu

#### A - Sauvegarde 
Les émulateurs permettent de faire une sauvegarde d’état. C’est une sauvegarde rapide qui enregistre l’état du jeu à l’instant où vous appuyez sur la combinaison de touches correspondante.
Avec ce système, plus besoin d’aller chercher un point de sauvegarde ou de recommencer les jeux depuis le début !

Vous pouvez utiliser ce que l’on appelle des Slots pour sauvegarder l’état du jeu. Un Slot est juste un emplacement de sauvegarde. 
Vous pouvez par exemple sauvegarder votre progression sur le Slot 0, puis si vous entrez dans un niveau difficile, utiliser le Slot 1 lorsque vous sauvegardez. De cette façon, si vous voulez sortir du niveau, vous avez toujours la possibilité de charger le Slot 0.

#### B - Commandes spéciales
Lorsque vous êtes dans le jeu, des commandes spéciales sont disponibles : 

Appuyez en même temps sur le bouton Hotkey (par défaut HOME ou “P3” situé au milieu de la manette) et sur un des boutons suivant : 

Y -> Sauvegarder l'état  
X -> Charger l'état  
START -> Quitter  
B -> Menu  
UP -> Sauvegarder dans le Slot -1  
DOWN -> Sauvegarder dans le Slot +1  
L1 -> Screenshot  
RIGHT -> Accélérer le jeu  

Dans FBA et Mame, utilisez la touche SELECT pour ajouter un crédit.

### V - Mises à jour
La mise à jour de la recalbox se fait via le menu, accessible en appuyant sur START. Branchez un câble réseau sur la recalbox, sélectionnez “Mettre à jour la recalbox” et appuyez sur A.

Le système redémarre après la mise à jour !


### VI - Fonctionnalités réseau
Lorsque vous branchez un câble réseau sur la recalbox, celle-ci partage automatiquement des dossiers sur le réseau. Sur votre ordinateur, allez dans l’onglet “Réseau” de l'explorateur Windows et sélectionnez la recalbox :
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/partagereseau-recalbox.jpg)



Vous accédez ensuite aux dossiers partagés par la recalbox :
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/partagereseau.jpg)



#### A - Ajouter ses propres jeux
À l'installation, seuls quelques émulateurs sont visibles. Pour voir les autres émulateurs, il vous suffit de transférer ou copier vos roms vers les dossiers correspondants au système de la rom.

Il est préférable de décompresser les fichiers avant de les copier. Pour la Super Nintendo par exemple, les .zip contiennent des .sfc ou des .smc, ce sont ces fichiers qui sont à copier.


Voici la liste des extensions supportées :

Nes : `.nes`  
MasterSystem : `.sms`  
Super Nes : `.smc` `.sfc`  
Megadrive : `.md` 
Playstation : `.img` `.iso` `.bin`  
Game Boy Advance : `.gba`  
Mame : `.zip`  
FBA : `.zip`  
Atari 2600 : `.a26` `.bin`  
MSX : `.mx1` `.mx2` `.rom`  
PcEngine : `.pce` `.iso`  
GameBoy : `.gb` `.gbc`  
Sega SG1000 : `.sg`
Sega CD : `.cue`

Si vous voulez partager vos jeux préférés, rendez-vous sur http://blog.recalbox.fr/forums/ dans le forum recalbox et participez avec nous aux mises à jour !

#### B - Captures d’écran
En appuyant sur Hotkey + L1 dans les émulateurs, vous pourrez faire une capture d’écran. La capture est ensuite placée dans le dossier “screenshots” accessible depuis le réseau. N’hésitez pas à venir partager sur nos forums vos meilleurs scores et vos meilleurs shots !

#### C - Faire une copie de ses sauvegardes
Sur le réseau, la recalbox partage un dossier “sauvegardes”. Ce dossier vous donne accès à toutes les sauvegardes des émulateurs. Vous pouvez donc transférer vos anciennes sauvegardes ou faire une copie de ce dossier afin d'avoir l'esprit tranquille...


### VII - La triche !
Dans le menu de RetroArch, accessible en appuyant sur Hotkey + B, allez dans Settings -> General Options et mettez Rewind sur ON. Essayez ensuite dans les jeux de faire la combinaison suivante, surtout quand vous êtes en mauvaise posture : 

Hotkey + GAUCHE.



### VIII - Problèmes

#### A - Problèmes avec la manette :

- *La manette PS3 clignote mais ne se synchronise pas.*   
Branchez le double câble USB sur deux ports USB de la recalbox, et branchez la manette sur l’autre extrémité du câble. Lorsque la manette clignote lentement, attendez 10 secondes, débranchez la manette, et appuyez sur le bouton HOME.

- *La manette ne clignote plus ou ne se synchronise pas.*   
Il faut réinitialiser la manette. Utilisez un trombone pour appuyer sur le bouton situé derrière la manette, à l'intérieur du petit trou, à droite de la visse du milieu. 
Appuyez ensuite sur le bouton HOME.

#### B - Autres problèmes

- *Il manque les coins de l’image sur la TV.*   
Utilisez la télécommande de la télévision pour accéder aux paramètres d’affichage. Il faut régler l’affichage sur  “1:1 pixel” ou “tout afficher“ pour que la TV ne perde pas une partie de l’image.
Sinon, allez dans le menu de la recalbox, dans les Options Système, et activez l'overscan.

#### C - Ma recalbox ne fonctionne plus
- En cas de vraie galère, placer la carte SD de la recalbox dans votre ordinateur pour sauvegarder vos roms, sauvegardes et screenshots.
Ensuite, branchez un clavier USB et un câble réseau sur la recalbox, et maintenez la touche MAJ en allumant la console. Un menu apparaît. Il vous suffit de sélectionner recalboxOS avec la touche ESPACE et de lancer l’installation avec la touche "i". Attention, cette procédure réinitialise la recalbox à ses valeurs d’usine. Toutes les données seront effacées.

#### D - Accès ROOT
- Utilisez le nom d'utilisateur `root` et le mot de passe `recalboxroot` 
- Vous pouvez vous connecter via SSH à la recalbox. 
- Vous pouvez accéder directement à un terminal en quittant EmulationStation avec F4 et en appuyant sur ALT+F2

### IX - recalbox.conf
Le fichier `recalbox.conf`, partagé via Samba dans le répertoire `system`, est utilisé pour modifier d'autres paramètres qui n'apparaîtront pas dans l'interface. Voir [[recalbox.conf|recalbox.conf-(FR)]]