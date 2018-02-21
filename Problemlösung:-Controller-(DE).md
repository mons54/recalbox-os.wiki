Es gibt einige nützliche Befehle um Geräte-Informationen zu bekommen. Diese werden dazu benutzt um dir bei der Lösungsfindung von Problemen zu helfen:   
  
* Dieser Befehl zeigt dir eine Liste aller verfügbaren Geräte an: `cat /proc/bus/input/devices`  
  
* Dieser Befehl zeigt dir Informationen zu verbundenen USB-Geräten an: `lsusb -v`.  
  
Der Ausgang könnte in etwa so aussehen:  
  
    Bus 005 Device 007: ID 06bd:2061 AGFA-Gevaert NV SnapScan 1212U (?)
    Bus 005 Device 004: ID 0402:5621 ALi Corp. USB 2.0 Storage Device
    Bus 005 Device 003: ID 0409:0059 NEC Corp. HighSpeed Hub  
  
* Dieser Befehl zeigt dir alle _udev_-Informationen über Geräte an, auf welche gewisse Regeln angewendet wurden:  
`for i in /dev/input/event*; do echo $i;udevadm info -q all -n $i;done`  
  
* Dieser Befehl zeigt dir eine Liste mit allen Buttons/Achsen/Tasten an, welche gefunden wurden (Sogar wenn es sich um eine Tastatur handelt):  
` for i in /dev/input/event*; do echo $i;(evtest $i) & ( evtestpid=$! && sleep 0.1 && kill -15 $evtestpid );done`  
  

***

**WICHTIG**  
Immer wenn du einen dieser Befehle ausführst, erhälst du meistens einen grösseren Output auf den Bildschirm. Deshalb raten wir ab, den gesamten Output direkt im Forum oder IRC-Channel zu posten. Benutze stattdessen eine andere Option wie z.B. http://pastebin.com/ und kopiere deinen Output dort hinein. Im Forum oder IRC-Channel kannst du nun einfach den Link dazu einfügen.
