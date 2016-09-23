Du kannst beim Aufstarten von ***recalbox*** ein paar Sekunden gewinnen, indem du **NOOBS** (New-Out-Of-The-Box-Software, Wiederherstellungspartition von ***recalbox***) zwingst direkt von der `boot`-Partition aufzustarten.  
  
Stecke deine SD-Karte in deinen Computer/Laptop ein. Öffne den Windows-Explorer und navigiere zur `RECOVERY`-Partition. Öffne diese und erzeuge darin die Textdatei `autoboot.txt`.  
  
Öffne `autoboot.txt` mit einem Texteditor deiner Wahl und füge in Abhängigkeit deiner ***recalbox***-Version folgende Linie hinzu:  
  
###Mit ***recalbox*** in Version 3.3.0  
  
* `boot_partition=5` 
  
###Mit ***recalbox*** in Version 4.0.0  
  
* `boot_partition=6`  
  
Diese Textdatei verhindert nun das Anzeigen des NOOBS Startbildschirms und bootet direkt in ***recalboxOS***.  
  
Wenn du den NOOBS Startbildschirm reaktivieren möchtest, musst du einfach die Textdatei `autoboot.txt` aus der `RECOVERY`-Partition deiner ***recalbox*** löschen.
