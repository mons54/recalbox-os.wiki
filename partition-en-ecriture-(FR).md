Depuis la version 4.0.0, le système de partition a été modifié pour limiter la corruption de votre microsd.   
De ce fait, les partitions suivantes sont accessible uniquement en lecture :    

Le fichier fstab (file systems table) est la table des différents systèmes de fichiers sur un ordinateur sous Unix/Linux :       il contient une liste des disques utilisés au démarrage et des partitions de ces disques. Pour chaque partition, il indique comment elle sera utilisée et intégrée à l’arborescence du système de fichiers global (c'est-à-dire le point de montage). Il se trouve généralement à /etc/fstab.


**extrait du fstab de recalboxOS : **      
   
```
# /etc/fstab: static file system information.
#
# <file system> <mount pt>     <type>	<options>         <dump> <pass>
/dev/mmcblk0p7  /              ext4	ro,noauto         0      1
proc		/proc	       proc     defaults	  0	 0
devpts		/dev/pts       devpts   defaults,gid=5,mode=620	  0	 0
tmpfs           /dev/shm       tmpfs    mode=0777         0      0
tmpfs           /tmp           tmpfs    mode=1777         0      0
tmpfs           /var           tmpfs    mode=1777         0      0
tmpfs           /run           tmpfs    mode=1777         0      0
sysfs		/sys	       sysfs    defaults	  0	 0
/dev/mmcblk0p6 /boot		vfat	defaults,ro	  0	 0

```

Vous pouvez être amené à modifier des fichiers dans 2 partitions de recalboxOS   
Partition de boot  /boot 
Partition du système  / 

Dans le fichier fstab les 2 partitions sont :    
`/dev/mmcblk0p6 /boot		vfat	defaults,ro	  0	 0`   
Elle contient config.txt et cmdline.txt   
   
`
/dev/mmcblk0p7  /              ext4	ro,noauto         0      1
`   
Elle contient le système.     
   


Pour passer temporairement votre partition en écriture vous devez via [putty ou winscp](https://github.com/recalbox/recalbox-os/wiki/acces-via-WinSCP-%28FR%29) tape la ligne suivante  :    

`mount -o remount,rw /boot`   
ou   
`mount -o remount,rw /`   
suivant les modifications que vous souhaitez apporter.  
   
Une fois les modifications réalisées, la partition sera remise en lecture au prochaine redémarrage du système.   

Lien utile : https://fr.wikipedia.org/wiki/Fstab

###Winscp en utilisant la console

Cliquer sur l'icone Console puis saisir la commande pour mettre la partition en écriture.   
<a href="http://www.zimagez.com/zimage/winscp01.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/winscp01.png" alt="Visionner l'image" /></a>   
   
<a href="http://www.zimagez.com/zimage/winscp02.php" target="_blank" title="Visionner l'image"><img src="http://www.zimagez.com/miniature/winscp02.png" alt="Visionner l'image" /></a>   


