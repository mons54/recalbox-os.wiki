## SSH Commands
**Gain Root**  

    ssh root@[IP address of Recalbox]

**Mount Recalbox in Read/Write Mode**  

    mount -o remount, rw /boot  

**Stop EmulationStation**  

    /etc/init.d/S31emulationstation stop  

**Reboot Emulationstation**  

    /etc/init.d/S31emulationstation start  

**Change the Root password**

    passwd
***


##Files
RPi specific configuration, like, the overscan settings, overclocking, default video mode etc...

    nano /boot/config.txt  

**Recalbox Configuration File**

    nano /recalbox/share/system/recalbox.conf