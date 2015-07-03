**- Pour sauvegarder** votre scrape de jeux tu dois avec l'accès root [a root access](https://github.com/digitalLumberjack/recalbox-os/wiki/Root-access-on-terminal-%28EN%29).   
<br>
Tu dois créer un dossier :

`mkdir /recalbox/share/system/backup_scrape/`

Ensuite, utilise cette commande pour sauvegarde tes différentes dossiers de scrape placés sur la partition partagé (share)

`cp -r /root/.emulationstation/downloaded_images /recalbox/share/system/backup_scrape/downloaded_images && cp -r /root/.emulationstation/gamelists /recalbox/share/system/backup_scrape/`

Donc maintenant now you have to go on your directory `system` shared on your network and backup the directory `backup_scrape` on  you PC.
<br>
<br>
<br>
<br>
**- Pour restaurer** cette sauvegarde sur ta recalbox, ajoute add your backup in the directory `system` shared on your network and use this command.

`cp -r /recalbox/share/system/backup_scrape/downloaded_images /root/.emulationstation/ && cp -r /recalbox/share/system/backup_scrape/gamelists /root/.emulationstation/`

Once the copy is done, reboot your recalbox and play.