Ce wiki a pour objectif de vous permettre de jouer au jeu DOS via l'émulateur DOSBox mis à disposition par RecalBox.

ATTENTION ! Il faut savoir qu'il y a une multitude de contexte possible, chaque jeu à sa spécificité. C'est pourquoi il est impossible, à l'heure actuelle, d'avoir quelque chose de "Plug&Play" sur l'émulation DOS.
Cependant, dans les grandes lignes et pour la majorité des jeux, c'est à peu près toujours la même chose.

Nous allons voir 3 cas de figure ici : 
1. le jeu ne nécessitant ni installation, ni support CD;
2. le jeu nécessitant une installation, mais pas de support CD;
3. le jeu nécessitant une installation et un support CD.

Mais avant cela, quelques généralités sur le fonctionnement de l'émulateur DOSBox mis à disposition par Recalbox : 
* Vos fichiers/dossiers de jeux seront à placer dans le répertoire "dos" du répertoire "roms"; il ne faut pas y placer un zip/rar mais bien les fichiers/dossiers du jeux après extraction d'une éventuelle archive;
* pour nommer vos répertoires de jeu dans le répertoire "dos", deux règles importante : 
+ suffixer le nom du répertoire par ".pc", cela permet à EmulationStation de repérer le répertoire et de le lister dans l'interface;
+ pour faire simple, éviter tant que possibles les espaces (" ") ou caractère spéciaux/accentués dans les noms, cela simplifiera l'accès;
* le répertoire du jeu (celui suffixé par ".pc") est automatiquement "monté" en tant que "C:" dès le lancement depuis EmulationStation; ainsi, vous devez bien avoir en tête que votre contexte se limite au répertoire du jeu en cours d'execution; le reste n'existe pas pour DOSBox;
* à l'intérieur du répertoire du jeu (celui suffixé par ".pc") on doit y placer un fichier "dosbox.bat"; ce dernier va nous permettre d'executer les commandes nécessaire à l'installation/configuration du jeu et à son lancement; à la mise en place d'un jeu, il faudra généralement éditer le "dosbox.bat" plusieurs fois (en lançant le jeu à chaque édition) afin de compléter les différentes étapes nécessaire à son fonctionnement; mais ce n'est à faire qu'une seule et unique fois, une fois que le jeu est installé/configuré et fonctionne, plus besoin d'y toucher; dernier point au sujet des fichiers "dosbox.bat" : vous pouvez les éditer avec des éditeurs textes basiques (comme notepad sous windows);


# le jeu ne nécessitant ni installation, ni support CD : 
le plus simple