# Bienvenue sur le wiki de recalboxOS !

## Introduction

**recalboxOS** est un système d’exploitation créé pour le Raspberry Pi, un mini ordinateur basé sur une architecture ARM. **recalboxOS** est le système d'exploitation de la recalbox, une console d'émulation prête à l'emploi. Pour plus d'informations, référez-vous au site http://www.recalbox.fr

**recalboxOS** utilise plusieurs éléments existants, comme [EmulationStation2](https://github.com/Aloshi/EmulationStation) en tant qu'interface, [piFBA](https://github.com/digitalLumberjack/pifba) et [RetroArch](https://github.com/libretro/RetroArch) comme émulateurs, [Raspberry Pi NOOBS](https://github.com/raspberrypi/noobs) comme système d'installation/recovery.

**recalboxOS** peut être décrit avec un mot : simple. Nous voulons fournir un système le plus convivial et intuitif possible. Pas besoin de modifier des fichiers de configuration ou de se connecter via un terminal SSH. Il suffit d'installer le système et de jouer. Le revers de la médaille est que nous avons dû faire des choix à votre place. Par exemple, il n'y a qu'un seul émulateur par système, celui qui selon nous est plus performant pour chaque machine.

### CARACTÉRISTIQUES ###

- Les systèmes supportés : Atari 2600, Atari 7800, NES, Game Boy, Game Boy color, Game Boy Advance, Super Nintendo, Famicom Disk System, Master System, Megadrive (Genesis), Gamegear, Game and Watch, Lynx, NeoGeo, NeoGeo Pocket, FBA (subset), iMame4all (subset), PCEngine, Supergrafx, MSX1/2, PSX, Sega Cd, Sega 32X, Sega SG1000, Playstation, ScummVM, Vectrex, VirtualBoy, Wonderswan
- Compilé avec buildroot, ce qui signifie que le système de fichier root ne pèse que 100Mo compressé.
- Le système de secours est basé sur NOOBS : possibilité de réinstaller le système directement depuis la carte SD, ou en obtenant la dernière version sur Internet.
- Mise à jour en ligne.
- Accès via le réseau aux répertoires des roms, captures d'écran et sauvegardes des parties.
- Partition des roms au format FAT32 : compatible avec tous les systèmes d'exploitation.
- Configuration de votre contrôleur de jeu directement depuis l'interface : une fois la configuration effectuée, elle sera compatible avec tous les émulateurs.
- Musiques de fond sur l'interface.
- Support intégré des manettes PS3 et des manettes Bluetooth Shanwan (associez une manette, et jouez !)
- Support en [français](https://github.com/digitalLumberjack/recalbox-os/wiki/Home-%28FR%29), [anglais](https://github.com/digitalLumberjack/recalbox-os/wiki/Home-%28EN%29), [portugais](https://github.com/digitalLumberjack/recalbox-os/wiki/Home-%28PT%29), [espagnol](https://github.com/digitalLumberjack/recalbox-os/wiki/Home-%28ES%29), [italien](https://github.com/digitalLumberjack/recalbox-os/wiki/Home-%28IT%29), et d'autres à venir si vous participez.
- Interface basée sur EmulationStation2 développé par Aloshi.
- Version de FBA optimisée avec support de 4 joueurs
- Utilisez les pins GPIO du Raspberry Pi comme contrôleurs de jeu.
- Gestion des favoris
- Support de gamepad virtuel [Miroof's Virtual Gamepad](https://github.com/miroof/node-virtual-gamepads) , utilisez votre téléphone comme manette

Suivant : [[Installation|Installation-(FR)]]