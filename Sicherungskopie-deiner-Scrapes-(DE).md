Um ein **Backup** oder eine **Wiederherstellung** deiner Scrapes zu machen, brauchst du zuerst [Root-Zugang](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29)  auf deiner ***recalbox***.  
Windows-Benutzer können [Putty] (http://www.putty.org/) oder [WinSCP] (https://winscp.net/eng/download.php) benutzen.  

##Backup

**1.** Erstelle das folgende Verzeichnis auf deiner ***recalbox***:  
  
`mkdir /recalbox/share/system/backup_scrape/`  
  
**2.** Benutze den folgenden Befehl um deine Scrape-Verzeichnisse in die _share_-Partition deiner ***recalbox*** zu kopieren:  
  
`cp -r /root/.emulationstation/downloaded_images /recalbox/share/system/backup_scrape/ && cp -r /root/.emulationstation/gamelists /recalbox/share/system/backup_scrape/`  
  
> Abhängig von der Menge der Scrapes, die zu gemacht hast, kann es einige Zeit dauern bis alles kopiert wurde. Bitte sei deshalb geduldig und warte bis der Vorgang erfolgreich abgeschlossen wurde.  
  
**3.** Navigiere nun auf deiner ***recalbox*** in das `backup_scrape`-Verzeichnis im `system`-Ordner und kopiere den Inhalt davon auf deinen Computer oder auf das Speichermedium deiner Wahl.  
  
##Wiederherstellung

**1.** Um das Backup deiner Scrapes auf deinem ***recalbox***-System **wiederherzustellen**, kopiere dein lokales Backup in das `backup_scrape`-Verzeichnis im `system`-Ordner auf deiner ***recalbox***. Führe nun folgenden Befehl aus:  
  
`cp -r /recalbox/share/system/backup_scrape/downloaded_images /root/.emulationstation/ && cp -r /recalbox/share/system/backup_scrape/gamelists /root/.emulationstation/`  
  
> Abhängig von der Menge der Scrapes, die zu gemacht hast, kann es einige Zeit dauern bis alles kopiert wurde. Bitte sei deshalb geduldig und warte bis der Vorgang erfolgreich abgeschlossen wurde.  
  
**2.** Starte deine ***recalbox*** neu, sobald der Kopiervorgang beendet wurde. Deine Scrapes sollten nun erscheinen.  
