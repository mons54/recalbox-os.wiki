Cave story is a freeware platform-adventure video game released in 2004 for the PC,see [http://www.cavestory.org/](http://www.cavestory.org/) for more informations.  
  
Firstly :  
you have to edit emulatorlauncher.sh :  
```
nano /recalbox/scripts/emulatorlauncher.sh  
```  
and add to the end :  
```  
if [[ "$emulator" == "nxengine" ]]; then  
	/recalbox/scripts/runcommand.sh 2 "$retroarchbin -L $retroarchcores/nxengine_libretro.so --config /recalbox/configs/retroarch/retroarchcustom.cfg \"$1\""  
fi  
```
Secondly :  
you have to edit es_system.cfg  
```  
nano /root/.emulationstation/es_systems.cfg  
```  
and add just before the   ```</systemList>```
```
<system>  
        <name>Ports</name>  
        <fullname>Ports</fullname>  
        <path>/recalbox/share/roms/ports/</path>  
        <extension>.exe .EXE .sh .SH</extension>  
        <command>/recalbox/scripts/emulatorlauncher.sh %ROM% "nxengine"</command>  
        <platform>ports</platform>  
        <theme>ports</theme>  
</system>  
```
Thirdly:  
add the cave story data directory in the ports directory by scp ou winscp

