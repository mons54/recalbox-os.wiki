Die `config.txt` wird vom Raspberry beim Startvorgang gelesen und enthält RPi-spezifische Konfigurationen, wie die Overscan-Einstellungen, Übertaktung, Standard Video Einstellungen, etc…

Zu finden ist die Datei unter `/boot/config.txt`.
Es gibt zwei Möglichkeiten, um die `config.txt` zu bearbeiten:


**SSH**

1. [Verbindung über SSH herstellen](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29)
2. Schreibrechte auf der Boot-Partition temporär aktivieren:

Befehl: `mount -o remount, rw /boot`

Am besten nutzt man `nano`, um die Datei zu bearbeiten:

`nano /boot/config.txt`

Jetzt noch mit „STRG+O“ speichern und das System neu starten.


**Noobs**

Schließt eine USB-Tastatur an und drückt die Umschalttaste während das _**recalbox**_ System startet, um so in das Recovery Menü zu gelangen. Anschließend drückt man die Taste „E“ für das Einstellungs-Menü und nimmt die Änderungen vor. Sprache und Tastaturlayout kann man mit „l“ und „k“ wechseln.