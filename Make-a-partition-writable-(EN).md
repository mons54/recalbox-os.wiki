Since ***recalbox 4.0.0*** the system is read-only to limit SD corruption.  
  
To make any changes to the system, enter the following via [SSH](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29):  
  
* For the boot partition: `mount -o remount,rw /boot`  
  
* For the system partition: `mount -o remount,rw /`  

The next time you restart, the system is read-only again.


### With WinSCP:

![winscp_60p](https://github.com/lackyluuk/recalbox-os/blob/master/wiki/images/WinSCP.PNG)
   

