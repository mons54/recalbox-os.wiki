Eine Neuerung seit ***recalbox*** 3.3-beta12 ist ein Web-Interface um auf die ***recalbox*** zugreifen zu können.  
  
Dieses Interface wurde entwickelt um es allen Benutzern (ob Anfänger oder Profi) zu ermöglichen, ihre eigene ***recalbox*** auf eine sehr einfache Art und Weise zu verwalten.

##Wie benutzt du das ***recalbox*** Web-Interface:  

* Öffne den Internet-Browser deiner Wahl
* Öffne danach die folgende Seite: `http://[IP-Adresse-Deiner-Recalbox]`
* Du siehst nun die Startseite des Managers  
  
Du findest deine ***recalbox*** bei den meisten Routerkonfigurationen zwischen den IP-Adressen `192.168.1.2` und `192.168.1.254`  
  
##Aussehen
  
Auf der Startseite des Managers, siehst du einen Bildschirm mit folgenden Menüs:  
  
![](https://github.com/lackyluuk/recalbox-os/blob/master/wiki/images/recalboxmanager.PNG)  
  
##Funktionen
  
* **Überwache deine System-Ressourcen:** Hier kannst du die vom System verwendeten Ressourcen wie z.B. Speicher, RAM, Temperatur etc. überwachen.  
* **Lesen und editieren der _recalbox_ Konfigurations-Datei:** Hier kannst du die _recalbox.conf_ anschauen und bearbeiten.  
  
* **Lese Recalbox Logs:** Hier hast du einen Einblick in die Log-Dateien von deiner ***recalbox***  
  
* **Verwalte alle unterstützen Bios Dateien für emulierte Systeme:** In diesem Tab siehst du alle von ***recalbox*** unterstützten BIOS-Dateien. Jene, die du bereits installiert hast werden **fett** dargestellt und mit einer Checkbox versehen. Mit der Checkbox kannst du deine BIOS-Dateien anwählen und nach Bedarf löschen.  
  
* **Verwalte Rom Dateien für emulierte Systeme:** In diesem Tab siehst du je einen Ordner für jedes vorhandene System. Klickst du auf ein System, siehst du alle deine ROMs für dieses System. Du kannst nun vorhandene ROMs löschen oder wenn du Neue hast, diese direkt dort in deine ***recalbox*** hochladen.  
  
* **Benutze das virtuelle Gamepad:** Wenn du mal keinen Controller zur Hand hast, kannst du das virtuelle Gampad benutzen. Dieses funktioniert am besten auf einem Smartphone oder auf einem Tablet.  
  
Der ***recalbox*** Manager wird standardmässig aktiviert beim Start. Wenn du ihn nicht benutzt, kannst du ihn auch deaktivieren in der _recalbox.conf_:  
  
Von  
  
    ## Recalbox Manager (http manager)  
    system.manager.enabled=1   
  
Zu  
  
    ## Recalbox Manager (http manager)  
    system.manager.enabled=0