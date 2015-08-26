#recalbox 3.3.X
#Notice v1.0.2

![](http://blog.recalbox.com/wp-content/uploads/2015/01/retrobox-etiquette.png)

http://www.recalbox.com

- I - [Première utilisation](#first-use)
- II - [Configuration](#configuration)
 - A - [Les manettes](#controllers)
   - 1 - [Les manettes PS3](#ps3controllers)
    - 2 - [Les manettes XBox 360](#xboxcontrollers)
    - 3 - [Ajouter une manette bluetooth](#btcontrollers)
    - 4 - [Configurer une manette](#configurecontrollers)
    - 5 - [Le mapping des boutons](#btnmapping)
    - 6 - [Le mapping du clavier](#keyboardmapping)
    - 7 - [Les contrôleurs GPIO](#gpiocontrollers)
    - 8 - [Virtual Gamepads](#virtualgamepads)
 - B - [Réglages système](#system-settings)
- III - [EmulationStation](#es)
 - A - [Présentation](#es-pres)
 - B - [Les options](#es-settings)
   - 1 - [Les options système](#es-settings-sys)
    - 2 - [Game settings](#es-settings-games)
    - 3 - [Controller settings](#es-settings-controllers)
    - 4 - [UI settings](#es-settings-ui)
    - 5 - [Sound settings](#es-settings-sound)
    - 6 - [Network settings](#es-settings-network)
 - C - [Controls](#controls)
 - D - [Favorites](#favorites)
 - E - [Scraper](#scrapper)
- IV - [During the game](#duringgame)
 - A - [Saves](#duringgame-saves)
 - B - [Special commands](#duringgame-special)
- V - [Updates](#updates)
- VI - [Network features](#network)
 - A - [Add your games](#network-add)
 - B - [Scummvm Games](#network-scummvm)
 - C - [Screenshots](#network-screenshots)
 - D - [Save your saves](#saves)
- VII - [Kodi Media Center](#kodi)
- VIII - [Troubleshooting](#trouble)
 - A - [Controllers](#trouble-controllers)
 - B - [Other](#trouble-other)
 - C - [Hard reset](#hard-reset)
 - D - [Root Access](#root-access)
- IX - [recalbox.conf](#recalbox.conf)




## Introduction
La recalbox est un système permettant de retrouver le plaisir de jouer aux jeux retro old school, de façon simple et conviviale.

Elle tourne sur un mini-ordinateur appelé Raspberry Pi, et utilise un ensemble d’émulateurs optimisés pour ce dernier.

## <a name='first-use'></a>I - Première utilisation
Le package de la recalbox contient les éléments suivant :
- Un raspberry Pi 1 ou 2
- Une carte µSD/SD de 16GB ou plus
- Un câble HDMI
- Une alimentation micro USB **>1.5AMP**
- Une manette USB ou Bluetooth

Référez vous à **[recalbox.com/diy](http://www.recalbox.com/diy)** pour plus d'informations à propos de votre première installation.

Une fois l'[[Installation|Installation-(FR)]] réalisée, la première chose à faire et de relier la recalbox avec la télévision à l’aide du câble HDMI.

Pour allumer la recalbox, il vous suffit de brancher l'alimentation micro USB sur votre recalbox.
De nombreuses manettes fonctionnent "out the box", mais si vous voulez configurer une manette USB, alors branchez une clavier USB à votre recalbox et regardez [Ajouter une manette USB](#configurecontrollers)

Pour éteindre le système :  pressez le bouton start de la manette et choisissez “Quitter” et “Éteindre le système”
Vous pouvez ensuite débrancher l’alimentation dès que l’écran est en veille.

## <a name='configuration'></a>II - Configuration

### <a name='controllers'></a>A - Les manettes
Les contrôlers _PS3 Dualshock_ et _Xbox 360_ sont supportés en mode « sans fil ». De nombreux contrôleurs **USB** and **Bluetooth** sont également supportés. Pour plus d'informations, regardez la [liste des périphériques compatibles.](https://github.com/digitalLumberjack/recalbox-os/wiki/Compatibility-%28EN%29)

#### <a name='ps3controllers'></a>1 – Les manettes PS3
Vous devez posséder un dongle bluetooth pour utiliser une manette sans fil PS3.
Il vous est impossible de recharger votre manette via le Rpi, vous devez donc les recharger en utilisant directement l'alimentation USB.
Ne branchez votre manette sur votre recalbox **uniquement** pour l'associer à cette dernière.
Afin d'associer une _manette PS3_, branchez la sur votre recalbox et **attendez 10 secondes**. Ce délai passé, vous pouvez alors la débrancher et appuyer sur le bouton Home.

Concernant les copies asiatiques de manettes PS3 dualshock 3 (GASIA or SHANWAN) regardez [[Pilotes des manettes PS3|PS3-controllers-drivers-(FR)]]

#### <a name='xboxcontrollers'></a>2 – Les manettes XBox 360
Les manettes sans fil Xbox 360 nécessitent un dongle spécifique pour fonctionner.
Si vous possèdez une manette Xbox 360 filaire ou sans fil, il vous est conseillé d'activer le [le pilote xboxdrv via recalbox.conf](https://github.com/digitalLumberjack/recalbox-os/wiki/recalbox.conf-%28FR%29) pour profiter du meilleur support possible de votre manette.

Puis redémarrez votre recalbox avec votre manette ou votre dongle branché.

#### <a name='btcontrollers'></a>3 - Ajouter une manette bluetooth
Pour ajouter une manette bluetooth, réglez votre manette sur le mode appairage.
Puis allez dans le menu avec le bouton start de votre manette ou entrée de votre clavier et sélectionnez ** Options manettes**.

Sélectionnez **Associer une manette bluetooth**:
[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/bluetooth-pair-350px.jpg)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/bluetooth-pair.jpg)

Une liste de manettes détectées apparaît, vous n'avez alors plus qu'à sélectionner votre manette et elle sera appairée ! Maintenant configurez votre manette si elle ne fait pas partie des manettes supportées !

Pour les utilisateurs de **8bitdo**, regardez [[8bitdo et recalbox|8bitdo-on-recalbox-(FR)]]. 

#### <a name='configurecontrollers'></a>4 - Configurer une manette
Il est possible d’ajouter une manette ou un stick arcade en USB sur la recalbox.

La plupart des modèles sont compatibles., regardez la [liste de compatibilitée](https://github.com/digitalLumberjack/recalbox-os/wiki/Compatibility-%28EN%29)

Après avoir branché votre manette/stick USB ou votre manette bluetooth appairée, pressez START sur une manette déjà configurée (ou la touche Entrée de votre clavier), puis allez dans le menu “Configurer les manettes”.

Vous n'avez plus qu'à suivre les instructions.

Le dernier bouton, le **HOTKEY** est un bouton qui va activer les combinaisons de touche, (regardez [Les commandes spéciales]()). Il est recommandé d'utiliser **L3** (le click du joystick sur une dualshock) ou _**SELECT**_.

Le nom des touches est basé sur les boutons de la Super Nintendo : 
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/snes-controller.jpg)

Les boutons L et R (avec L2 R2 L3 L3) sont basés sur les manettes Playstation.

Pour passer les boutons que vous n'avez pas, pressez un bouton pendant 2 secondes. La configuration passera automatiquement au bouton suivant.

De retour à l'écran de configuration des manettes, vous pouvez assigner une manette à un joueur. _Votre manette est maintenant configurée !_

#### <a name='btnmapping'></a>5 - Le mapping des boutons

Pour les manettes à 6 boutons (snes, psx, arcade etc), les boutons sont mappés pour correspondre à ceux de la manette originale.
Pour les manettes à 2 boutons (nes, pcengine, gameboy etc) les boutons mappés sont B et A.

#### <a name='keyboardmapping'></a>6 - Le mapping du clavier

Si vous avez totalement raté la configuration de votre manette ou que vous voulez simplement configurer une manette, vous pouvez brancher un clavier USB sur la recalbox.
Entrée est **START**, Espace est **SELECT**, Q est **RETOUR**, S est **OK**

#### <a name='gpiocontrollers'></a>7 - Les contrôleurs GPIO 
Vous pouvez connecter vos boutons et joysticks arcade directement sur les GPIO du Raspberry Pi. Regardez [[Les contrôleurs GPIO |GPIO-controllers-(FR)]]

Vous pouvez également connecter des manettes originales de PSOne, Nes, Snes, Megradrive , etc. Regardez [[Les contrôleurs DB9 et Gamecon|DB9-and-Gamecon-controllers-(FR)]]

#### <a name='virtualgamepads'></a>8 - Virtual Gamepads

Avec le projet de Miroof [Virtual Gamepads](https://github.com/miroof/node-virtual-gamepads) vous pouvez ajouter jusqu'à 4 manettes avec vos smartphones/tablettes !
Démarrez le naviguateur web de votre smartphone, puis tapez l'adresse IP de votre recalbox suivie du port de communication (port=8080). Vous pouvez trouver l'adresse IP de votre recalbox dans le menu [Réglages réseau](#user-content-6---network-settings)

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/virutalgamepad_touch_zones-350px.png)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/virutalgamepad_touch_zones.png)

Pour plus d'informations, regardez [[Virtual Gamepad|Virtual-Gamepad-(FR)]]

### <a name='system-settings'></a>B - Réglages système
Vous avez deux possibilitées de configurer votre recalbox. L'interface de Emulationstation propose de nombreuses options de configurations. Voir [Réglages de EmulationStation](#es-settings)

Mais si vous désirez un réglagler finement chaque émulateur un par un, vous devez regarder **[[recalbox.conf|recalbox.conf-(FR)]]**


## <a name='es'></a>III - EmulationStation

### <a name='es-pres'></a>A - Présentation

Lorsque vous allumez la recalbox, vous accédez à l'interface Emulationstation. Celle-ci vous permet de lancer vos jeux, de régler certaines options ou de mettre à jour la recalbox.

Le premier écran est celui des Systèmes : 

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/emulationstation-350px.jpg)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/emulationstation.jpg)


Il liste les consoles et systèmes disponibles. 


### <a name='es-settings'></a>B - Les options

En pressant start, vous serez en mesure de modifier certains réglages système.
[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/settings-350px.jpg)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/settings.jpg)

#### <a name='es-settings-sys'></a>1 - Les options système
Vous accèderez aux **informations système**, **la sélection de la langue**, **aux réglages de l'overclocking**; **ceux de mise à jour** et **ceux de Kodi**.
Vous pouvez modifier l'overclock de votre RPi1. Le classement des presets d'overclock, par ordre croissant de vitesse, donne : 
*NONE* < *HIGH* < *TURBO* < *EXTREM*
Le réglage Extrem peut annuler la garanti de votre RPi, mais il s'agit **du seul** qui vous donnera de bonnes performance avec tous les émulateurs du RPi1.

Il est également conseiller d'overclocker le RPi2 si vous voulez émuler la N64.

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