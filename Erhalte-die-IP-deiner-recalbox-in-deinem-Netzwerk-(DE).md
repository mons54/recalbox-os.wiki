Es gibt mehrere Möglichkeiten die IP-Adresse deiner ***recalbox*** abzufragen.  
  
Stelle sicher, dass deine ***recalbox*** läuft und mit deinem lokalen Netzwerk, entweder via Ethernet-Kabel oder mit WiFi, verbunden ist.  
  
:warning: Die IP-Adresse ist nicht fix. Es ist möglich, dass sie nach jedem Neustart wechselt. Du kannst deiner ***recalbox*** jedoch eine fixe IP-Adresse zuweisen über die [manuellen IP Einstellungen]().  
  
##Über die _recalbox_ Netzwerkeinstellungen

**Seit _recalbox_ v3.3.0**:  
  
Drücke *Start* und navigiere zu _Netzwerkeinstellungen_. Die aktuelle IP-Adresse wird hier angezeigt.  
  
##Mit Microsoft Windows
* Drücke die `Windowstaste` und `R` gleichzeitig
* Gib `cmd` ein und drücke `Enter`
* Nun öffnet sich ein Terminalfenster. Tippe nun dort `ping recalbox` ein und drücke `Enter`
* Du solltest nun folgende Nachrichten angezeigt bekommen, jedoch mit anderen Werten:  
  
> Pinging RECALBOX with 32 bytes of data  
  
> Reply from 192.168.0.XX: Bytes=32 time=1ms TTL=128  
  
> Reply from 192.168.0.XX: Bytes=32 time=1ms TTL=128  
  
> Reply from 192.168.0.XX: Bytes=32 time=1ms TTL=128  
  
> Ping statistics for [...]  
  
* War der Ping-Vorgang erfolgreich, so kennst du nun die IP-Adresse deiner ***recalbox***.  
  
##Mit Apple OS X
* Starte das ‘Terminal'. Es befindet sich unter ‘Utilities’ im ‘Applications’ Ordner
* Tippe dort `arp -a` ein
* Eine Liste mit mit allen im Internet verbundenen Geräten wird dir in Form von IP-Adressen angezeigt.
* Eine Raspberry Pi IP-Adresse wird oft in dieser Form angegeben `192.168.0.X`.
* Du kennst nun die IP-Adresse deiner ***recalbox***  
  
###Andere Lösungen
* Es gibt viele Smartphone-Apps, die dein lokales Netzwerk scannen können und dir alle verbundenen Geräte anzeigen.  
* Du kannst dich auch über einen Browser auf deinem Router einloggen und die Liste mit allen verbundenen Geräten abrufen.  
