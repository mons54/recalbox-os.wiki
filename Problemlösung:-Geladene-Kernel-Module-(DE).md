Der Linux-Kernel bietet die Möglichkeit, Module zur Laufzeit zu laden und entladen. Unter einem Kernelmodul versteht man im Allgemeinen einen Teil bzw. eine Erweiterung des Kernels. So sind z.B. alle Hardwaretreiber (z.B. WLAN-Karte, Soundkarte...) als Modul angelegt.  
  
Mit den Befehlen `lsmod` oder `kmod list` können alle aktuell geladenen Module angezeigt werden. _lsmod_ wie auch _kmod list_ kennen keine weiteren Optionen, die Ausgaben sind identisch.  
  
1. Erhalte Root-Zugriff auf deine ***recalbox*** (siehe [Link](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29))
2. Führe den Befehl `lsmod` aus.
3. Du kannst nun die benötigten Informationen kopieren und in einem Forumsthread oder auf Github als Issue einfügen um Hilfe zu bekommen.  
  
Hier siehst du ein Beispiel von einem _lsmod_-Ausgang:  
  
     Module                  Size  Used by    Tainted: G
     mk_arcade_joystick_rpi     2835  0
     8192cu                509620  0
