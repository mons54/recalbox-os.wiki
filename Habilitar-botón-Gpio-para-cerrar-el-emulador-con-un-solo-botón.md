 Este script python habilita un botón para cerrar el emulador mediante el uso de un solo botón y no dos, HK+Start, como funciona por defecto.  
 El Script es compatible con cualquier función previa o script asignado al botón que se vaya a usar para salir del emulador.  
 Se puede asignar a cualquier botón durante la instalación ya que no afecta al funcionamiento previo del sistema.  
 Una vez instalado, para cerrar el emulador hay que mantener presionado el botón asignado en el instalador el tiempo que se haya seleccionado para que se cierre el emulador.

**Se necesita:**
* Una raspberry pi con recalbox que utilice controles Gpio (no es necesario boton libre)
* La raspberry debe estar configurada para disponer de [acceso a internet](https://github.com/recalbox/recalbox-os/wiki/Manual-%28ES%29/_edit#es-settings-network)
* Un ordenador desde el cual poder establecer una [sesión SSH](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29) con tu sistema recalbox (en windows o mac necesitaras algún programa para ello tipo putty o similar)


**Instalación:**  
* Abre una sesión SSH con tu raspberry/recalbox
* Una vez conectado copia y pega el siguiente comando en tu raspberry/recalbox  
`wget --quiet --show-progress -O /recalbox/share/system/exit-emu-1b https://gist.githubusercontent.com/Phantiss/bae3525cc643a9714c4ebc60167ed2d7/raw/6932a7cfb2c8c1b414bb1b393bf9219c266b804f/exit-emu-1b-installer && chmod 755 /recalbox/share/system/exit-emu-1b && /recalbox/share/system/exit-emu-1b install`  
 
El Instalador mostrará una lista de las posibles asignaciones de puertos Gpio correspondientes al mapeado de Gpio para recalbox coincidiendo con la imagen siguiente:  
![mapa de puertos GPIO](https://camo.githubusercontent.com/11bb2710fe442ef81c35af5f6579dd0036e74bc4/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6378786c386667686b6537786f346a2f6d6b5f6a6f79737469636b5f6172636164655f4750494f73622532422d686b2d56322e6a70673f7261773d31)  
Tras seleccionar el puerto del botón al que quieres que se asigne el script, el instalador pedirá el tiempo de pulsación de botón para salir del emulador, debes teclear el tiempo deseado en segundos.
**(es importante dar respuesta a las dos preguntas o el instalador fallará)**.  
Si algo sale mal durante la instalación simplemente repite el proceso.  

Después de unos segundos si el resultado es un mensaje en pantalla que dice Starting button, entonces todo ha ido bien y el script ya esta instalado y el botón operativo, en caso contrario asegúrate que tu recalbox tiene acceso a Internet y vuelve a poner el comando anterior en una sesión SSH.

**Archivos instalados**

* [/recalbox/scripts/rpi-exit-emu-1b.py](https://gist.github.com/Phantiss/f6e37fa7ae0041bd51a9c8d8c9c6537d)
* [/etc/init.d/S98exit-emu-1b](https://gist.github.com/Phantiss/460eb6f2dfcbe5d8ac26791554907cac)  
* [/recalbox/share/system/exit-emu-1b](https://gist.github.com/Phantiss/1960191116bb00957e216f1425e95197)  

### Desinstalar:  
* Abre una sesion [SSH](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-(EN))  
* Teclea `/recalbox/share/system/exit-emu-1b uninstall`

### Información:  
En la configuración por defecto de Retroarch el script cierra los emuladores por fuerza bruta mediante un comando killall, lo que en función del core en uso puede provocar perdida de algún cambio de configuración del emulador realizado durante la partida. Por ejemplo sucede con Mame2003. 
Para evitarlo he implementado el cierre del emulador vía comando de red para Retroarch.

**Nota:**  
 Este cambio solo afecta a Retroarch, aunque con ello quedan cubiertos la mayoría de los emuladores del sistema, emuladores como Fb2x, scummvm o mupen64plus se siguen cerrando por fuerza bruta, en cuanto averigüe otra manera la implementaré.

**Trucos:**  
* Si en algún momento necesitas asignar la función de cierre de emulador a otro botón, o variar el tiempo que hay que mantener pulsado el mismo, solo tienes que teclear `/recalbox/share/system/exit-emu-1b install` en una sesión [SSH](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-(EN)).  
* Si modificas la configuración de tu emulador y saliendo con el botón asignado en la instalación estos se pierden, asegúrate de que en el archivo:  
`/recalbox/share/system/configs/retroarch/retroarchcustom.cfg`  
o en el archivo personalizado de configuración de retroarch que utilices el párametro:  
`network_cmd_enable` tiene valor `= "true"`.
* Si por cualquier motivo el script deja de funcionar y el botón pierde su función de cerrar el emulador puedes recuperar su funcionamiento mediante el comando:   
`/etc/init.d/S98exit-emu-1b restart  `  
que deberás teclear en una sesión [SSH](https://github.com/recalbox/recalbox-os/wiki/Root-access-on-terminal-%28EN%29)
