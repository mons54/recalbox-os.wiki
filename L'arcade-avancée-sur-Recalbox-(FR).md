Intro : Il est si facile d'ajouter des jeux consoles sur recalbox que chacun perd sa motivation des qu'il faut creuser un peu plus pour faire tourner les jeux arcade.

Maintenant que c'est dit, ce que vous devez savoir c'est que les émulateurs basés sur Mame sont compatibles avec un version particulière de la rom. La version 3.1 d'un émulateur Mame demandera la rom dans sa version 3.1 (pour simplifier, en réalité c'est beaucoup plus compliqué que ça)

Pour vérifier cette compatibilité, vous devez utiliser clrmamepro et le [[tutoriel correspondant|Vérifier la version de vos roms avec clrmamepro (FR)]].

Si vous voulez gagner du temps, vous pouvez trouver ici la list des jeux mame les plus importants et leur état de fonctionnement sur mame et fba_libretro :
[BestArcade4Recalbox-3.3.0b16_v1.1](https://docs.google.com/spreadsheets/d/1F5tBguhRxpj1AQcnDWF6AVSx4av_Gm3cDQedQB7IECk/edit#gid=131171669&vpid=A179)

Si vous êtes débutants la page suivante vous expliquera la configuration la plus simple pour jouer rapidement à des jeu arcade : [[L'arcade facile sur Recalbox]]

### Il y a quatre systèmes différents pour émuler les jeux d'arcade sur la RecalBox:

#### piFBA
*    piFBA est le plus puissant des émulateurs arcade sur la RecalBox
*    Il utilise le set de rom MAME version: **FBA 0.2.96.71** qui est basé sur le set MAME 0.114 (Avril 2007)
 * Poids : 3.62GB
 * Romsets émulées : 684 (Pas de clone dans ce set)
*    Vous pouvez trouver la liste des jeux compatibles sur la RecalBox à l'emplacement suivant [/recalbox/share/roms/fba/clrmamepro/piFBA_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba/clrmamepro/piFBA_gamelist.txt)
*    Vous trouverez le fichier .dat pour vérifier les roms avec clrmamepro à l'emplacement suivant [/recalbox/share/roms/fba/clrmamepro/fba_029671_od_release_10_working_roms.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba/clrmamepro/fba_029671_od_release_10_working_roms.dat)

#### imame4all
*    imame4all est recommandé pour les vieux jeux qui ne fonctionnent pas avec piFBA
*    Il utilise le set de rom MAME version: **0.37b5** (Juillet 2000)
 * Poids : 1.86GB
 * Romsets émulées : 2 270 (inclu clones etc...)
 * Active Sets 2241/2241
 * ·Parents 560/560
 * ·Clones 990/990
 * ·Others 690/690
 * ·BIOS 1/1
 * _(Si un jeu ne marche pas dans le romset 0.37b5, vous pouvez essayer avec le jeu du romset mame 0.81)_
*    Vous pouvez trouver la liste des jeux compatibles sur la RecalBox à l'emplacement suivant [/recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all_gamelist.txt)
*    Vous trouverez le fichier .dat pour vérifier les roms avec clrmamepro à l'emplacement suivant [/recalbox/share/roms/mame/clrmamepro/imame4all.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all.dat)

####lr-mame2003
_Recalbox (v3.3.0-beta-11)_
*    lr-mame2003 est un emulateur plus récent que imame4all. Beaucoup plus de jeux sont fonctionnels mais cet émulateur n'est disponible que sur RPI2
*   mame romset version : **0.78** (December 2003)
 * Taille : 1.86GB
 * Romsets emulés : 4 705 (includes clones etc...)
 * Active Sets 4705/4705
 * ·Parents 1042/1042
 * ·Clones 2039/2039
 * ·Others 1624/1624
 * ·BIOS 1/1
*    Vous pouvez trouver la liste des jeux compatibles sur la RecalBox à l'emplacement suivant _(bientôt)_
*    Vous trouverez le fichier .dat pour vérifier les roms avec clrmamepro à l'emplacement suivant [/recalbox/recalbox-os/master/wiki/dat/mame2003.dat](https://raw.githubusercontent.com/recalbox/recalbox-os/master/wiki/dat/mame2003.dat)

#### libretro FBA
*    libretro FBA est un core de libretro basé sur FBA, il est le seul a faire tourner certains systèmes (CPS3 par exemple) mais est moins rapide que piFBA

_Recalbox (v3.2.11)_ 
*    Il utilise le set de rom FBA version: **FBA 0.2.97.30** qui est basé sur le set MAME 0.154 (Juillet 2014)
 * Poids : 9.15GB
 * Romsets émulés : 3 369 (inclu clones etc...)
 * Active Sets 3369/3369
 * ·Parents 710/710
 * ·Clones 2146/2146
 * ·Others 508/508
 * ·BIOS 5/5
*    Vous pouvez trouver la liste des jeux compatibles sur la RecalBox à l'emplacement suivant [/recalbox/board/recalbox/share/roms/fba_libretro/fba_libretro_gamelist.txt](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba_libretro/fba_libretro_gamelist.txt)
*    Vous trouverez le fichier .dat pour vérifier les roms avec clrmamepro à l'emplacement suivant [/recalbox/share/roms/fba_libretro/clrmamepro/imame4all.dat](https://raw.githubusercontent.com/digitalLumberjack/recalbox-buildroot/recalbox/board/recalbox/share/roms/fba_libretro/clrmamepro/fbalibretro.dat)

_Recalbox (v3.3.0-beta-07)_
*    Il utilise le set de rom FBA version : *FBA 0.2.97.36* qui est basé sur le set MAME 0.161(April 2015)
 * Romsets émulés : 3 743 (includes clones etc...)
 * Active Sets 3743/3743
 * ·Parents 802/802
 * ·Clones 2408/2408
 * ·Others 533/533
 * ·BIOS 6/6  

_Recalbox (v3.3.0-beta-15)_
*    Il utilise le set de rom FBA version : *FBA 0.2.97.37* qui est basé sur le set MAME 0.167
*    Vous pouvez trouver le changelog de FBA à l'emplacement suivant [fbalpha changelog](http://www.fbalpha.com/view/227/)
*   Vous pouvez trouver la liste des jeux compatibles sur la RecalBox [/libretro/libretro-fba/blob/master/gamelist.txt](https://github.com/libretro/libretro-fba/blob/master/gamelist.txt)
*   Vous trouverez le fichier .dat pour vérifier les roms avec clrmamepro à l'emplacement suivant [/recalbox/recalbox-os/master/wiki/dat/fba_0.2.97.37.dat](https://raw.githubusercontent.com/recalbox/recalbox-os/master/wiki/dat/fba_0.2.97.37.dat)


##### Neogeo system    
> the Neogeo  system is not an emulator itself. You need to configure the core to use, in [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28EN%29). This will allow you to visually separate the NeoGeo games, to the other arcade games, they will appear as a dedicated system in the inferface