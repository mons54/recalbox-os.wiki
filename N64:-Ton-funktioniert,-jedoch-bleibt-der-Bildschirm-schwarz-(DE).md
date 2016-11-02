Der N64 Emulator befindet sich in der Beta Phase. Einige Spiele funktionieren perfekt, andere nicht. Wenn ein Spiel gestartet wird, kann es vorkommen dass zwar der Ton, aber kein Bild vorhanden ist.

Eine mögliche Lösung ist:

* Drücken Sie `F4`, um EmulationStation zu beenden
* Drücken Sie `ALT + F2` an einer kabelgebundenen Tastatur, um die Befehlskonsole anzuzeigen
* Login mit dem Benutzer `root` und dem Passwort `recalboxroot`
* Geben Sie folgendes ein: `cd ../recalbox/scripts`    
* Danach `nano emulatorlauncher.sh`, um die Datei zu bearbeiten
* Finden Sie folgende Zeilen:
`if [[ « $emulator » == « n64″ ]]; then /recalbox/scripts/runcommand.sh 4 « SDL_VIDEO_GL_DRIVER=/usr/lib/libGLESv2.so mupen64plus –corel…`
* Ersetzen Sie die Zahl `4` durch die Zahl `2`
* Nun müssten die Zeilen wie folgt aussehen:
`if [[ « $emulator » == « n64″ ]]; then /recalbox/scripts/runcommand.sh 2 « SDL_VIDEO_GL_DRIVER=/usr/lib/libGLESv2.so mupen64plus –corel…`
* Drücken Sie `STRG + X`, um den Editor zu beenden, und dann `Y`, um die Änderungen zu speichern.

Zum Schluss noch einen Neustart des Systems durchführen.