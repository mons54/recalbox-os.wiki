Du kannst einen Bluetooth Controller auch manuell verbinden, anstatt ihn durch deine ***recalbox*** suchen lassen:  

***

**1.** Zuerst brauchst du [Root-Zugriff]( https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29) auf deiner ***recalbox***  
  
**2.** Bringe danach deinen Controller in den Verbindungsmodus (Association mode) und führe folgenden Befehl aus:  
  
`hcitool scan`  
  
**3.** Das gibt dir die MAC-Adresse deines Controllers zurück, was ungefähr so aussieht:  
  
`aa:bb:cc:dd:ee:ff               Name:Bluetooth HID`  
  
**4.** Stelle danach die Verbindung zu deinem Controller mit folgendem Befehl her:  
  
`hidd --connect aa:bb:cc:dd:ee:ff`  
  
**6.** Starte EmulationStation neu:  
  
`/etc/init.d/S31emulationstation start`
