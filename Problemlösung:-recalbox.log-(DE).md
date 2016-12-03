Hier wird erklärt, wie du auf deine ***recalbox*** Logdateien zugreifen kannst. Das kannst du entweder über den ***recalbox***-Manager oder über das Terminal.  
  
Den ***recalbox***-Manager findest du [HIER](https://github.com/recalbox/recalbox-os/wiki/recalbox-Manager-Web-Oberfl%C3%A4che-%28DE%29)  
  
Über das Terminal (z.B. Putty) geht es so:  
  
1. Erhalte Root-Zugriff auf deine ***recalbox*** (siehe [Link](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29))
2. Führe folgenden Befehl aus, um die letzten 100 Zeilen von _recalbox.log_ zu erhalten: `tail -100 /root/recalbox.log`  
  
Hier siehst du ein Beispiel eine _recalbox.log_-Ausgangs mit den letzen 10 Zeilen:  
  
     # tail -100 /root/recalbox.log
     ---- recalbox-config.sh ----
     wlan0 be used as wifi interface
     starting wifi
     udhcpc (v1.23.1) started
     Sending discover...
     Sending select for 192.168.12.182...
     Lease of 192.168.12.182 obtained, lease time 259200
     deleting routers
     adding dns 192.168.12.4
               inet addr:192.168.12.182  Bcast:192.168.12.255  Mask:255.255.255.0
