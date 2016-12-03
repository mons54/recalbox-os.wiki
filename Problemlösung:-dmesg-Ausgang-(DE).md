**dmesg** steht für «**d**isplay **mes**sa**g**e» und ist ein Programm, welches die Kernel-Meldungen (genau: die Meldungen des Kernel-Ringpuffers) auf den Bildschirm ausgeben kann.  
  
Das Programm ist dann nützlich, wenn Fehler im System gesucht werden, z.B. warum neue Hardware nicht korrekt erkannt oder eingebunden wird.  
  
Im Folgenden wird erklärt, wie du **dmesg** benutzt:  
  
1. Erhalte Root-Zugriff auf deine ***recalbox*** (siehe [Link](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29))
2. Entferne das USB-Gerät mit welchem das Problem auftaucht.
3. Führe den Befehl `dmesg` aus. Merke dir die letzte Zeile die auf dem Bildschirm ausgegeben wird.  
4. Stecke das vorhin entfernte USB-Gerät wieder ein.
5. Führe den Befehl `dmesg` erneut aus.
6. Du kannst nun die benötigten Informationen kopieren und in einem Forumsthread oder auf Github als Issue einfügen um Hilfe zu bekommen.  
  
Hier siehst du ein Beispiel von einem WiFi-Dongle:  
  
     [    2.817251] usb 1-1.4: new high-speed USB device number 5 using dwc_otg
     [    2.918993] usb 1-1.4: New USB device found, idVendor=7392, idProduct=7811
     [    2.919019] usb 1-1.4: New USB device strings: Mfr=1, Product=2, SerialNumber=3
     [    2.919030] usb 1-1.4: Product: 802.11n WLAN Adapter
     [    2.919041] usb 1-1.4: Manufacturer: Realtek
     [    2.919052] usb 1-1.4: SerialNumber: 00e04c000001
