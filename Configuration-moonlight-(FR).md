#**1 - Intro**

ce tutoriel a pour But de paramétré Moonlight sur la recalbox

vous aves besoin de : 
- la manette que vous utilisé 
- le fichier Moonligth.sh.hide 
- un compte Steam 
- une carte Nvidia Compatible Gamestream 


#**2 - Paramétrage de Moonlight**

**_1-/ Si vous partez d'un frech install:_**

aller dans le //recalbox/roms/moonlight ou via ssh dans /recalbox/share/roms/moonlight
dans le répertoire vous devriez avoir : 
Moonlight.sh.hide
Moonlight.conf 

**_2-/ Si vous partez d'une beta plus ancienne que la Beta7:_**

recuperez le fichier **Moonlight.sh.hide**
Ici => 

renommez **Moonlight.sh.hide** en **Moonlight.sh**
ouvrez avec notepad ++ ou autre le script Moonlight.sh
supprimez tout et remplacer par ce qui suit 
[Moonlight.sh.hide_v2](https://github.com/steak3/recalbox-buildroot/blob/unified/board/recalbox/share/roms/moonlight/Moonlight.sh.hide_v2)

remplacez aussi **moonlight_ip=YOUR_IP_HERE** par **moonlight_ip=192.168.x.x** <== Correspond a l'adresse de votre PC

maintenant sauvegardez votre fichier

supprimez **Moonlight.conf** il risque ce posez problème 


en SSH dans le répertoire /recalbox/share/roms/moonlight lancer les commande suivante : 
- ./Moonlight.sh pair

si tout ce passe bien vous aurez le message suivant :

   **Too many options: No such file or directory    
   Can't open configuration file: hosts/192.168.x.x.conf    
   Generating certificate...done    
   Please enter the following PIN on the target PC: 9958    
   Succesfully paired**

vous aurez alors une fenetre popup Nvidia ou vous devrez rentrer vortre pin    

maintenant la configuration de la manette avec la commande suivante:    
- ./Moonlight.sh map    

suivez les instructions a l'ecran.    

rebootez la recalbox et profité de moonlight.    


#**3 - ANNEXE** 

vous avez aussi la possibilité de parrametré l'affichage de votre moonlight

720p en 30fps    
1080p en 30fps    

720p en 60fps    
1080p en 60fps    

il faut pour cela Modifier la Ligne 23 du Moonlight.sh comme ceci:    

cmd="moonlight stream -remote **-1080 -60fps** -keydir ${moonlight_keydir} -mapping ${moonlight_mapping} ${moonlight_ip}" ;;    
et remplacez les parametre **en gras** en fonction de la qualité souhaitées


