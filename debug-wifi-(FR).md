comment se connecter en wifi ?

Pré-requis 

* Vérifier que votre dongle wifi fait parti de la [liste de compatibilité](https://github.com/recalbox/recalbox-os/wiki/Compatibility-%28EN%29)
* Vérifier que votre clé wifi soit en WPA, ne contienne pas de caractères spéciaux
* Vérifier que votre wifi est en mode découverte

**Configuration via emulationstation**
Se rendre dans le menu d emulationstation (Start) 
Options Réseau > Wifi sur On et entrer les informations SSID, Clé
Redemarrer recalbox.


**[Via recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28FR%29)**

* Connecter recalbox via le câble réseau en rj45
* Modifier le fichier recalbox.conf via winscp et notepad++ ou putty en utilisant la commande nano pour l'édition
* Activer le wifi 
* Supprimer les points virgules devant les deux lignes
* Enregistrer , fermer la session et redémarrer recalbox.

Si vous n'avez pas la possibilité de connecter un câble réseau
Il faut sortir d emulationstation avec les touches suivantes: 

F4 suivi de alt+F2 puix editer recalbox.conf avec la commande nano

Enregistrer les modifications puis rebooter.

Si aucune de ses astuces ne fonctionnent ou que votre dongle wifi ne fait pas parti de la liste de compatibilité
 merci de poster un [dmesg complet](https://github.com/recalbox/recalbox-os/wiki/D%C3%A9pannage-dmesg-output--%28FR%29) sur le forum en donnant les informations sur le modèle de votre dongle.
