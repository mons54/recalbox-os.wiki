Die `config.txt` wird vom Raspberry beim Startvorgang gelesen und enthält RPi-spezifische Konfigurationen wie die Overscan-Einstellungen, Übertaktung, Standard Video Einstellungen, etc…

Zu finden ist die Datei unter `/boot/config.txt`.
Es gibt zwei Möglichkeiten, um die `config.txt` zu bearbeiten:


**SSH**

* [Verbindung über SSH herstellen](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29)
* Schreibrechte auf der Boot-Partition temporär aktivieren:  
Befehl: `mount -o remount, rw /boot`

* Am besten benutzt du `nano`, um die Datei zu bearbeiten:  
Befehl: `nano /boot/config.txt`

* Jetzt noch mit "STRG + X" speichern und schliessen. Danach das System neu starten.


**Noobs**

Schliesse eine USB-Tastatur an und drücke die Umschalttaste während ***recalbox*** startet, um so in das Recovery-Menü zu gelangen. Anschließend drücke die Taste „E“ für das Einstellungs-Menü und nimm die Änderungen vor. Sprache und Tastaturlayout können mit „l“ und „k“ gewechselt werden.