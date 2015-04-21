**- To backup** your scrape you must get [a root access](https://github.com/digitalLumberjack/recalbox-os/wiki/Root-access-on-terminal-%28EN%29).   
<br>
Create the needed directory :

`mkdir /recalbox/share/system/backup_scrape/`

Then, use this command to backup your scrape directories on your share partition.

`cp -r /root/.emulationstation/downloaded_images /recalbox/share/system/backup_scrape/downloaded_images && cp -r /root/.emulationstation/gamelists /recalbox/share/system/backup_scrape/`

So now you have to go on your directory `system` shared on your network and backup the directory `backup_scrape` on  you PC.
<br>
<br>
<br>
<br>
**- To restore** this backup on your recalbox's system, add your backup in the directory `system` shared on your network and use this command.

`cp -r /recalbox/share/system/backup_scrape/downloaded_images /root/.emulationstation/ && cp -r /recalbox/share/system/backup_scrape/gamelists /root/.emulationstation/`

Once the copy is done, reboot your recalbox and play.