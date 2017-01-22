The PS4 controllers have an integrated audio module that prevents the broadcast of sound on your tv, or speaker.  
You need to blacklist audio module.   
    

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
  