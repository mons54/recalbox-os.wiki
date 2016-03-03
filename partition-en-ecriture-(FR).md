Depuis la version 4.0.0, le système de partition a été modifié pour limiter la corruption de votre microsd.   
De ce fait, les partitions suivantes sont accessible uniquement en lecture :    


**extrait du fstab : **      
   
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

Les 2 partitions sont :    
`/dev/mmcblk0p6 /boot		vfat	defaults,ro	  0	 0`   
contient config.txt et cmdline.txt   
   
`
/dev/mmcblk0p7  /              ext4	ro,noauto         0      1
`   
contient le système.     
   


Pour passer temporairement votre partition en écriture vous devez via [putty ou winscp](https://github.com/recalbox/recalbox-os/wiki/acces-via-WinSCP-%28FR%29) tape la ligne suivante  :    

`mount -o remount,rw /boot`   
ou   
`mount -o remount,rw /`   
suivant les modifications que vous souhaitez apporter.  
   
Une fois les modifications réalisées, la partition sera remise en lecture au prochaine redémarrage du système.


