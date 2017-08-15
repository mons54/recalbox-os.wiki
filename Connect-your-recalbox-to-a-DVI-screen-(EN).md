You have connected your ***recalbox*** on a DVI screen but you get a black screen?

Just [edit the config.txt file](https://github.com/digitalLumberjack/recalbox-os/wiki/Edit-the-config.txt-file-%28EN%29) and comment the line  
  
* `hdmi_drive=2`  
  
with a #:  
  
* `#hdmi_drive=2`  
  
Since ***recalbox 4.0.0***, the `/boot` partition is **read-only**.  
So before editing your `config.txt`, you must mount your `/boot` partition with read-write rights:  

* Get [root access](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29) and type the following command: `mount -o remount, rw /boot`
