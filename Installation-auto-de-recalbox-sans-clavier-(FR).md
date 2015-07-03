Vous pouvez installer recalboxOS automatiquement sur votre RapberryPi sans avoir besoin d'un clavier USB.

Suivez ces différentes étapes :

1. Télécharger et dézipper la dernière version de recalboxOS

2. Supprimer le dossier dans `os` celui qui ne correspond pas à votre RPi.  Si vous avez un RPi1 supprimer  `recalboxOS-rpi2`, si vous avez un RPi2 supprimer `recalboxOS-rpi` 

3. Editer le fichier  `recovery.cmdline` et ajouter `silentinstall` à la liste des arguments :  
`runinstaller quiet vt.cur_default=1 elevator=deadline`  
devient 
`runinstaller quiet vt.cur_default=1 elevator=deadline silentinstall`

Quand vous booterez votre Pi maintenant avec la carte SD contenant la version de recalbox modifié que vous venez de créer, il installera automatiquement recalboxOS au démarrage.