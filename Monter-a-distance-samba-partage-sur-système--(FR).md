Vous pouvez monter un répertoire partagé distant grâce à samba sur votre recalbox.

Cela peut être utilisé pour monter le répertoire SHARE depuis le réseau.

Premièrement, vous allez avoir besoin d' [[acceder en tant que root|Root-access-on-terminal-(EN)]] à votre recalbox.

**Manuellement**

Pour monter le répertoire distant, utilisez la commande :
```
mount -t cifs //serverip/directory  /mountpoint -o user=user,password=password,uid=0,gid=0,rw
```  
Par exemple, s'il s'agit d'un répertoire partagé nommé roms sur le serveur 192.168.1.10 que vous vouelz monter sur /media/roms, faites :
```
mount -t cifs //192.168.1.10/roms  /media/roms -o user=samba,password=password,uid=0,gid=0,rw
```


**Au démarrage**

Pour monter le répertoire distant au démarrage et pour remplacer le répertoire /recalbox/share, vous devez éditer le fichier `/etc/fstab` et ajouter la ligne suivante :
```
//192.168.1.10/share /recalbox/share cifs user=samba,password=password,uid=0,gid=0,rw 0 0
```
en l'adaptant à vos besoins.

Astuce : Si le nom de votre répertoire contient un espace, remplacez le par `\040` dans le fichier `/etc/fstab`
