## Information
Dans le [premier guide](N64 : Textures haute résolution (FR)) vous avez appris comment utilisez les packs de textures haute résolutions 

## Général
Pour certain jeu, différents pack de textures ont été crée.
Le problème étant qu'ils ont en général tous le même nom.
Si vous voulez utilisez plusieurs version, suivez ce guide.

## Déroulement
For each version of the hi-res texture we edit the internal rom name.   
When this is done we will edit the names of the hi-res textures.   

## What we need:
Dans ce guide, nous utiliserons N64 Rom Renamer par Einstein II. (google est votre ami) pour éditer le nom interne de la rom.
Vous aurez aussi besoin d'un batch de renommage (exemple sous Windows : AntRenamer).
Pour ce guide nous utiliserons Better Rename (MAC OSX). 

## C'est parti

#### Editez le nom interne de la rom
- Ouvrez N64 Rom Renamer avec les droits admin (cela ne fonctionnait pas sans pour moi).

![](https://cloud.githubusercontent.com/assets/21189571/24708781/34a419e8-1a18-11e7-8751-c46bc0f495d0.png)

- Appuyez sur F2 ou allez dans Tools - Headereditor F2
- Validez l'avertissement

![](https://cloud.githubusercontent.com/assets/21189571/24708944/ae3da576-1a18-11e7-9f43-0db16524c2f4.png)

![](https://cloud.githubusercontent.com/assets/21189571/24708984/d29d0af6-1a18-11e7-83cc-fc455245b885.png)

- En haut à gauche cliquez sur l'icone de dossier et sélectionnez votre rom (pour notre exemple, nous utiliserons Mario Kart 64)

![](https://cloud.githubusercontent.com/assets/21189571/24709113/2c9691d0-1a19-11e7-8704-d9217ebf926a.png)

- Ici vous pouvez éditer le nom interne de la rom

##### Attention
Le nom ne peut pas être trop long.
La longueur totale des lettres et espaces doit être respectée.
Dans notre cas, nous voyons que MARIOKART64 possède neuf espaces en plus de son nom, ce qui nous donne la longueur totale possible pour le nom interne.   

![](https://cloud.githubusercontent.com/assets/21189571/24709501/667ddcb8-1a1a-11e7-927f-e7b5276d766d.png)

- Dans notre exemple, nous supprimerons quatre espaces qui seront remplacés par quatre lettre (SNES)

![](https://cloud.githubusercontent.com/assets/21189571/24709636/d69617ae-1a1a-11e7-9ec6-5d9d43e1983b.png)

- Sauvegardez les modification puis cliquez sur Back

Le nom interne de la rom a été modifié avec succès.

Renommez ensuite le fichier rom, exemple : Mario Kart 64 SNES Edition.ext
Le nom de fichier de la rom n'est pas important pour les textures.


#### Editez le pack de textures haute résolutions et les fichiers:

Notre (exemple) de structure de fichier de notre pack haute résolutions ressemble à cela :

![](https://cloud.githubusercontent.com/assets/21189571/24709885/a5b8cdba-1a1b-11e7-9623-d0ee243b5af3.png)

Le dossier et les fichiers sont nommés MARIOKART64 sont bien sur maintenant incorrect après que nous ayons modifié le nom interne de la rom. 
Nous devons corriger cela.


- Ouvrez Better Rename
- Category: Text
- Action: Replace text

- Replace: MARIOKART64
- With: MARIOKART64SNES

![](https://cloud.githubusercontent.com/assets/21189571/24710019/1caa6e4c-1a1c-11e7-82da-1b7ddfa3d05d.png)

Après le renommage, vous devez vérifier que tout les noms correspondent.
Si le nom de dossier et les noms de fichiers correspondent, vous pouvez copier votre pack de texture.


##### Par précaution   
Ancien nom de dossier: MARIOKART64
Ancien nom de fichier dans le dossier: MARIOKART64#......


Nouveau nom de dossier: MARIOKART64SNES
Nouveau nom de fichier dans le dossier: MARIOKART64SNES#... 


### FIN

Suivi ces étapes pour chaque pack de textures haute résolutions voulu.