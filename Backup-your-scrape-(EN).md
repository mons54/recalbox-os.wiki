**- To backup** your scrape you must have [root access](https://github.com/digitalLumberjack/recalbox-os/wiki/Root-access-on-terminal-%28EN%29).   
<br>
Create this needed directory :

`mkdir /recalbox/share/system/backup_scrape/`

Use the following command to backup your scrape directories to the share partition.

`cp -r /root/.emulationstation/downloaded_images /recalbox/share/system/backup_scrape/downloaded_images && cp -r /root/.emulationstation/gamelists /recalbox/share/system/backup_scrape/`

So now you have to go to your directory `system` shared on your network and backup the directory `backup_scrape` on  you PC.
<br>
<br>
<br>
<br>
**- To restore** this backup on your recalbox's system, add your backup in the directory `system` shared on your network and use this command.

`cp -r /recalbox/share/system/backup_scrape/downloaded_images /root/.emulationstation/ && cp -r /recalbox/share/system/backup_scrape/gamelists /root/.emulationstation/`

Once the copy is done, reboot your recalbox and play.