Der nachfolgende Artikel zeigt, wie du einen temperaturgeregelten Lüfter in ***recalbox*** implementieren kannst.  
  
*Das ist lediglich ein Beispiel und zeigt nur einen von unendlich vielen Möglichkeiten, wie du einen Lüfter implementieren kannst*

# Software
## Allgemeines
* Alle Scripts auf der ***recalbox*** liegen im Verzeichnis `cd /recalbox/scripts`. Damit es kein Durcheinander gibt, solltest du deine eigenen Scripts auch hier ablegen.
* Alle Startup-Scripts liegen im Verzeichnis `cd /etc/init.d`.  
  
## Vorgehen
### Erstellung des eigentlichen Lüfter-Scripts
* Melde dich im Terminal mit [[Root-Zugang|https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-(DE)]] auf deiner ***recalbox*** an.
* Da das System standardmässig nur lesbar ist, musst du dir Schreibrechte verschaffen mit `mount -o remount rw, /`
* Navigiere zum Verzeichnis `/recalbox/scripts` mit `cd /recalbox/scripts`
* Erzeuge hier dein Lüfterscript mit `nano fanControl.py` (Du kannst auch einen anderen Namen benutzen).
* Kopiere den folgenden Code in das Script:  
  
`#!/usr/bin/env python`

    import os
    import time
    import RPi.GPIO as GPIO

    GPIO.setwarnings(False)
    GPIO.setmode(GPIO.BCM)
    #Set max. temperature of CPU
    TEMP_MAX = 75
    #Set ON-Time for the fan when the max. temperature has reached
    ON_TIME = 200
    #Set pin 14 as transistor gate
    GATE = 14
    #Set pin 14 as an output and shut down
    GPIO.setup(GATE, GPIO.OUT)
    GPIO.output(GATE, False)
 
    def getCPUtemperature():
        res = os.popen('vcgencmd measure_temp').readline()
        return(res.replace("temp=","").replace("'C\n",""))
 
    while True:
    
        temp_float = float(getCPUtemperature())
        
        try:
            if (temp_float > TEMP_MAX):
                # ein
                GPIO.output(GATE, True)
                time.sleep(ON_TIME)
                # aus
                GPIO.output(GATE, False)
            else:
                GPIO.output(GATE, False)
			
        except KeyboardInterrupt:
            print float(getCPUtemperature())
            print "power off fan..."
            GPIO.output(GATE, False)
            print "cancelling..."
        	
        time.sleep(2)
  
* Schliesse und speichere den Editor mit `CTRL + X`
* Dein Skript muss jetzt noch ausführbar gemacht werden mit dem Befehl `chmod +x fanControl.py` (Oder wie dein Script heisst).
* Du kannst das Script testen ob es auch funktioniert mit `/recalbox/scripts/fanControl.py start` (Da es eine While-Schlaufe ist, kannst du das Script mit `CTRL + C` wieder beenden.  
  
### Erstellung des Startup-Scripts
* Navigiere zum Verzeichnis `/etc/init.d` mit `cd /etc/init.d`
* Wie du ein Startup-Skript richtig erzeugst, kanns du hier nachlesen: [[Start-Script erstellen|https://github.com/recalbox/recalbox-os/wiki/Eigenes-Startup-Script-hinzuf%C3%BCgen-%28DE%29]]
* Erzeuge hier dein Startup-Script, mit welchem du dein Lüfter-Script starten wirst, mit `nano S32StartFanControl.py` (Du kannst auch einen anderen Namen benutzen).
* Kopiere den folgenden Code in das Script:  
  
`#!/usr/bin/python`

    import subprocess

    try:
	subprocess.Popen(["python","/recalbox/scripts/fanControl.py"])
	
    except KeyboardInterrupt:
	print "Quit"
  
* Schliesse und speichere den Editor mit `CTRL + X`
* Dein Skript muss jetzt noch ausführbar gemacht werden mit dem Befehl `chmod +x S32StartFanControl.py` (Oder wie dein Script heisst).
* Du kannst das Script testen ob es auch funktioniert mit `/etc/init.d/S32StartFanControl.py start`
* Dieses Script startet nun bei einem Neustart dein `fanControl.py`-Script in `/recalbox/scripts` im Hintergrund.

# Hardware
Wenn du einen Lüfter verbaust, welcher mit mehr als 3.3V betrieben wird, solltest du einen Transistor als Schalter verwenden, da die GPIO-Pins als High-Level nur 3.3V liefern können.  
  
* Sehr wichtig ist der Vorwiderstand für das Transistor-Gate, damit er nicht zu viel Strom bekommt.
* Mit dieser Konfiguration wird der Lüfter nach Herunterfahren deiner ***recalbox*** ausgeschaltet.
  
Hier siehst du eine Illustration, wie das gelöst werden kann. Die Illustration passt mit dem oben gezeigten Code überein.

![](https://github.com/lackyluuk/recalbox-os/blob/master/wiki/images/FanControlHardware.PNG) 
