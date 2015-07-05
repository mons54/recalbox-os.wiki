Vous pouvez vous demander pourquoi c'est si difficile d'ajouter des jeux arcades en comparaison avec les jeux consoles.

Cela est tellement facile pour ajouter des jeux consoles qu'on perd toute motivation pour faire marcher les jeux arcades.

Maintenant que c'est dit, ce que vous devez savoir c'est que les émulateurs basés sur Mame sont compatibles avec un version particulière de la rom. La version 3.1 d'un émulateur Mame demandera la rom dans sa version 3.1 (pour simplifier, en réalité c'est beaucoup plus compliqué que ca)

Pour vérifier cette compatibilité, vous devez utiliser clrmamepro et le [[tutoriel correspondant|Vérifier la version de vos roms avec clrmamepro (FR)]].

### Il y a trois méthodes différentes pour émuler les jeux d'arcade sur la RecalBox:

* ####piFBA
 * piFBA est le plus puissant des émulateurs arcade sur la RecalBox
 * Il utilise le set de rom version 029671
 * Vous pouvez trouver la liste des jeux compatibles sur la RecalBox à l'emplacement suivant /recalbox/share/roms/fba/clrmamepro/piFBA_gamelist.txt
 * Vous trouverez le fichier .dat pour vérifier les roms avec clrmamepro à l'emplacement suivant /recalbox/share/roms/fba/clrmamepro/fba_029671_od_release_10_working_roms.dat

* #### imame4all
 * imame4all est recommandé pour les vieux jeux qui ne fonctionnent pas avec piFBA
 * Il utilise le set de rom de mame v0.37b5
 * Vous pouvez trouver la liste des jeux compatibles sur la RecalBox à l'emplacement suivant /recalbox/board/recalbox/share/roms/mame/clrmamepro/imame4all_gamelist.txt
 * Vous trouverez le fichier .dat pour vérifier les roms avec clrmamepro à l'emplacement suivant /recalbox/share/roms/mame/clrmamepro/imame4all.dat

* #### libretro FBA
 * libretro FBA est un module de libretro basé sur FBA, il amène un compatibilité avec de nouveau jeux (CPS3 par exemple)
 * Il utilise le set de rom v0.2.97.35 de FBA
 * Vous pouvez trouver la liste des jeux compatibles sur la RecalBox à l'emplacement suivant /recalbox/board/recalbox/share/roms/fba_libretro/fba_libretro_gamelist.txt
 * Il n'y a pour le moment pas de fichier .dat, si vous l'avez n'hésitez pas à nous contacter.

