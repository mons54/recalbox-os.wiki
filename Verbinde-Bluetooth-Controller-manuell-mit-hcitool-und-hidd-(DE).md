Du kannst einen Bluetooth Controller auch manuell verbinden, anstatt ihn durch deine ***recalbox*** suchen lassen:  
  
* Zuerst brauchst du [Root-Zugriff]( https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29) auf deiner ***recalbox***  
  
* Bringe danach deinen Controller in den Verbindungsmodus (Association mode) und führe folgenden Befehl aus:  
  
`hcitool scan`  
  
* Das gibt die die MAC-Adresse deines Controllers zurück, was ungefähr so aussieht:  
  
`aa:bb:cc:dd:ee:ff               Name:Bluetooth HID`  
  
* Stelle danach die Verbindung zu deinem Controller her:  
  
`hidd --connect aa:bb:cc:dd:ee:ff`  
  
* Starte EmulationStation neu:  
  
`/etc/init.d/S31emulationstation start`
