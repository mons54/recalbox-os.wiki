Cave-Story ist ein Freeware-Plattform – Abenteuer-Videospiel, das im Jahr 2004 für den PC erschienen ist. Siehe auch [http://www.cavestory.org/](http://www.cavestory.org/) für mehr Informationen.  
  
##Für **_recalbox_**-Version 3.2.11
####1. Schritt:
Öffne die Datei _emulatorlauncher.sh_:  
  
`nano /recalbox/scripts/emulatorlauncher.sh ` 
  
Füge am Schluss der Datei die folgenden Zeilen ein:  
  
    if [[ "$emulator" == "nxengine" ]]; then  
    	/recalbox/scripts/runcommand.sh 2 "$retroarchbin -L $retroarchcores/nxengine_libretro.so --config /recalbox/configs/retroarch/retroarchcustom.cfg \"$1\""  
    fi  
  
####2. Schritt:
Öffne die Datei _es_system.cfg_  
  
`nano /root/.emulationstation/es_systems.cfg  `
  
Füge die folgenden Zeilen ein vor `</systemList>`
  
    <system>  
            <name>Ports</name>  
            <fullname>Ports</fullname>  
            <path>/recalbox/share/roms/ports/</path>  
            <extension>.exe .EXE .sh .SH</extension>  
            <command>/recalbox/scripts/emulatorlauncher.sh %ROM% "nxengine"</command>  
            <platform>ports</platform>  
            <theme>ports</theme>  
    </system>  
  
####3. Schritt:
Füge das Cave-Story Datenverzeichnis in das _ports_-Verzeichnis mit SCP oder WinSCP:  
1) Gehe auf [http://www.cavestory.org/](http://www.cavestory.org/).  
2) Lade dir die englische Windows-.zip-Version (pre-patched) herunter. Die französiche Version funktioniert nicht.  
3) Entpacke die .zip-Datei in ein Verzeichnis, das du _cave_story_ oder so nennst.  
4) Benenne die Datei `doconf.exe` zu `doconf.exe.old` um.  
5) Lege das gesamte Verzeichnis in deiner **_recalbox_** ab unter _/recalbox/share/roms/ports/_. Eventuell musst du das _ports_-Verzeichnis zuerst erzeugen.  
6) Starte deine **_recalbox_** neu und los gehts!  

##Für **_recalbox_**-Version 3.3.0
Füge das Cave-Story Datenverzeichnis in das _share_-Verzeichnis mit SCP oder WinSCP:  
1) Gehe auf [http://www.cavestory.org/](http://www.cavestory.org/)  
2) Lade dir die englische Windows-.zip-Version (pre-patched) herunter. Die französiche Version funktioniert nicht.  
3) Entpacke die .zip-Datei in ein Verzeichnis, das du _cave_story_ oder so nennst.  
4) Benenne die Datei `DoConfig.exe` zu `DoConfig.exe.old` um.  
5) Lege das gesamte Verzeichnis in deiner **_recalbox_** ab unter _/recalbox/share/roms/cavestory/_ `mit WinSCP unter Windows`  
Unter Linux: `scp cave_story root@RECALBOXIP:/recalbox/share/roms/cavestory/`   
6) Starte deine **_recalbox_** neu und los gehts!  
