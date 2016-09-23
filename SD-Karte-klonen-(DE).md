Um deine SD-Karte zu **klonen** und so ein vollständiges **Backup** deiner ***recalbox*** zu erhalten, kannst du folgende Software-Anwendungen benutzen:  
* **Windows**: [Win32 Disk Imager](http://sourceforge.net/projects/win32diskimager/) with the READ function
* **MacOS X**: [ApplePi Baker]( http://www.tweaking4all.com/software/macosx-software/macosx-apple-pi-baker/)
* **Linux**: Benutze den DD-Befehl in der Kommandozeile (Terminal). Mehr Informationen dazu findest du unten. 

##Linux

###Backup

Stecke deine SD-Karte in deinen Computer ein.  
    
Bestimme welches Gerät deine verwendete SD-Karte ist:  
  
`sudo fdisk -l`
  
Navigiere auf deinem PC zum Verzeichnis in welches du dein Backup ablegen willst. Dort kannst du mit folgendem Befehl deine SD-Karte extrahieren und komprimieren:  
  
`sudo dd if=/dev/sdX | gzip -9 > ./recalbox-JJJJMMTT-sdb.img.gz`  

Der Buchstabe X muss mit der Nummer der SD-Karte ersetzt werden, welche du zu Beginn ausgewählt hast. Das Datum sollte ebenfalls angepasst werden: z.B. recalbox-20160923-sdb.img.gz.  

###Wiederherstellung
  
Um dein Backup **wiederherzustellen**, stecke eine SD-Karte (formattiert in FAT32) in deinen PC/Laptop ein und führe den folgenden Befehl aus:  
  
`gunzip ./recalbox-JJJJMMTT-sdb.img.gz | sudo dd of=/dev/sdX`  

Auch hier wieder steht der Buchstabe X für die SD-Karte welche du ausgewählt hast.  

Sobald dieser Vorgang erfolgreich abgeschlossen wurde, hast du ein vollständiges Backup deiner ***recalbox*** auf der SD-Karte.
