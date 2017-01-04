Um die Knöpfe und Achsen eines Joysticks zu testen / kalibrieren, kannst du das Tool `jstest` benutzen. Dieses Tool zeichnet alle Events auf, die von einem Joystick ausgelöst wurden.  

***

**1.** Melde dich mit [Root-Zugriff]( https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29) auf deiner ***recalbox*** an.  
  
**2.** Überprüfe ob das System dein(e) Joystick(s) erkannt hat indem du folgenden Befehl ausführst:  
  
    cat /proc/bus/input/devices  
  
**3.** Wurden deine Joysticks erkannt, wird für jedes einzelne Gerät eine Gerätedatei angelegt, welches gerätespezifische Daten beinhaltet und für das Tool `jstest` benötigt wird. Diese Gerätedateien kannst du sehen, wenn du die `/dev/input`-Dateien aufrufst:  
  
    ls /dev/input/js*
  
**4.** Du kannst nun die Gerätedatei als Argument dem Tool `jstest` übergeben um den Joystick zu testen. Wenn du z.B. den ersten Joystick testen willst, führe folgenden Befehl aus:  
  
    jstest /dev/input/js0
  
Wichtig ist dabei das `js0`. Willst du den zweiten Joystick testen, so ersetze `js0` mit `js1` am Ende des Befehls.  
  
**5.** Du solltest nun einen Ausgang bekommen, der so aussieht wie der Folgende, einfach mit anderen Daten:  
  
    Driver version is 2.1.0.
    Joystick (Logitech Logitech Cordless RumblePad 2) has 6 axes (X, Y, Z, Rz, Hat0X, Hat0Y)
    and 12 buttons (BtnX, BtnY, BtnZ, BtnTL, BtnTR, BtnTL2, BtnTR2, BtnSelect, BtnStart, BtnMode, BtnThumbL, BtnThumbR).
