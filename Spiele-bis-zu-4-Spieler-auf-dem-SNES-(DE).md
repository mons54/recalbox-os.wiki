Mit **_recalbox_** kannst du mit bis zu 4 Spielern SNES (Super Nintendo) spielen.  
  
Dazu brauchst du 4 Controller (1 Controller pro Spieler) welche alle konfiguriert sind.
Bearbeite die [[recalbox.conf|recalbox.conf-(DE)]]-Datei und ersetze den SNES-Emulator durch `snes9x_next`.  
  
    # ------------ I - EMULATORS CHOICES ----------- #
    ## You can override the global configuration here
    snes.core=snes9x_next  
  
Speichern und **_recalbox_** neustarten.  
  
Starte ein SNES Spiel, z.B. _Micro Machines_. Öffne danach das RetroArch-Menü mit **Hotkey + B** und ändere die folgenden Parameter:  
  
    Setting / Configuration / Save Configuration On Exit : ON
    Setting / Input / User 2 Device Type / Multitap
    Quick menu / Restart Content  
  
Du kannst die Einstellung _Save Configuration On Exit_ wieder zurück auf _OFF_ setzen, wenn du das Spiel neugestartet hast. Falls du das nicht machst ist die Gefahr grösser, dass ungewollte Änderungen beim Beenden von RetroArch gespeichert werden.  
  
Und voilà. Das Spiel funktioniert und du bist der Star der Party!  
