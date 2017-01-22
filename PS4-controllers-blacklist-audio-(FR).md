Certains PS4 controllers ont un module audio intégré qui empêche la diffusion du son sur votre tv ou haut-parleur.  
Vous devez blacklister ce module audio pour récupérer le son sur votre périphérique. 
    

Connexion en ssh via putty     
    
Monter la partition :
```
mount -o remount,rw /   
```
Editer le fichier : 
```
nano /etc/modprobe.d/blacklist.conf   
```
Ajouter cette ligne :   
```
blacklist snd-usb-audio  
```
Sauvegarder & rebooter   
  