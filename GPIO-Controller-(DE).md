***recalboxOS*** beinhaltet den [mk_arcade_joystick_gpio](https://github.com/digitalLumberjack/mk_arcade_joystick_rpi) - Treiber, durch welchen du Controller direkt an die GPIO-Pins anschliessen kannst.  
  
Wenn du also einen **Bartop**, eine **Arcade-Machine**, oder eine **portable Gamekonsole** bauen willst, brauchst du keine USB-Controller, um zu spielen. Du kannst die Steuerelemente direkt an die GPIO-Pins anschliessen.  
  
Der Treiber kann bis zu **2 Controller** verwalten, welche je aus einem **4-Wege-Joystick** und **9 Knöpfen** bestehen.  
  
Falls du ein Raspberry Pi B Revision benutzt, schaue dir die [mk_arcade_joystick Pinbelegung](https://github.com/digitalLumberjack/mk_arcade_joystick_rpi/blob/hotkeybtn/README.md#pinout) direkt an.  
  
##Pinbelegung
Lass uns die Pinbelegung anhand eines Panels mit 7 Knöpfen und folgender Anordnung betrachten:  

     ↑   Ⓨ Ⓧ Ⓛ  
    ← →	 Ⓑ Ⓐ Ⓡ Ⓗ
     ↓  

Mit Ⓡ _= Rechter Auslöser = TR_, Ⓛ _= Linker Auslöser = TL_ and Ⓗ _= Hotkey = HK_  
  
Wenn du ein RPi B+, RPi 2 oder ein RPi 3 benutzt, musst du die Knöpfe und den Joystick nach folgendem Schema verdrahten:  
  
![rpi2 pinout](https://github.com/lackyluuk/recalbox-os/blob/master/wiki/images/GpioControllerPinout.PNG)  
  
Die Knöpfe kannst du **direkt auf Ground (GND)** verdrahten, da der Treiber _gpio internal pullups_ aktiviert. Das bedeutet, die GPIO-Eingänge haben den Logiklevel **High** und werden bei Knopfdruck auf GND zum Logiklevel **Low** gezogen.  
  
Wie bereits weiter oben erwähnt, funktioniert diese Pinbelegung beim RPi B nicht. 
  
## Konfiguration

Damit deine GPIO-Controller auch ordungsgemäss funktionieren, musst du deinen Treiber in der [[recalbox.conf|recalbox.conf-(DE)]] aktivieren. Dazu musst du folgende Zeile auf 1 setzen: 
  
 `controllers.gpio.enabled=1`  
  
Und schon hast du es geschafft! Die GPIO-Controller sind in den Systemen, sowie im Front-End bereits Out-Of-The-Box konfiguriert.
