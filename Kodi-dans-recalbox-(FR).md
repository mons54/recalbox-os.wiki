Kodi est intégré à recalbox.

Vous pouvez le démarrer soit en pressant le bouton **X**, soit en pressant START et en sélectionnant la première entrée du menu.

Le fichier [[recalbox.conf|recalbox.conf-(FR)]] contient des options à propos de Kodi. Vous pouvez choisir d'activer/désactiver les options suivante : 
- kodi
- le raccourci de démarrage sur le bouton **X**
- l'auto-démarrage de Kodi au boot de recalbox
   
Les manettes sont supportées dans Kodi. Vous pouvez également utiliser la fonction **HDMI CEC** de votre téléviseur, et controler Kodi avec la télécommandes de votre TV.   
Vous pouvez également utiliser des applications comme **Yatse**, pour piloter Kodi depuis votre smartphone/tablette.   

# Configuration de Yatse : 
**Premièrement vous aurez à démarrer Kodi sur votre recalbox.**

Après avoir installé l'application Yatse sur votre smartphone, Yatse cherchera sur votre réseau local les sessions de Kodi disponibles.   

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_1-300px.png)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_1.png)

Vous pouvez passer cette étape et aller dans la configuration manuelle.   
Vous devez alors saisir l'adresse IP de votre recalbox sur votre réseau (affichée dans le menu _Options Réseau_ de votre recalbox) et le port utilisé **8081**   

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_2-300px.png)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_2.png)

Votre application Yatse est alors connectée :    

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_3-300px.png)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/yatse/configure_yatse_for_kodi_recalbox_3.png)

Si vous aimez Yatse, n'oubliez pas d'acheter le débloqueur d'application afin d'obtenir de nouvelles fonctionnalités et soutenir les développeurs.

 ## Pas de son sur la sortie Jack :

Si vous avez configuré Kodi pour utiliser la sortie Jack (à la place de HDMI) et que vous n'obtenez aucun son, essayer d'ajouter ces variables de configuration dans le fichier `/boot/config.txt` : 
```
hdmi_ignore_edid_audio=1
hdmi_force_edid_audio=0
```
Cela forcera Kodi à utiliser la sortie Jack.