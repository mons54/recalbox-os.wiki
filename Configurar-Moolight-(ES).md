** #1. Introduccion **

Moonlight es una implementación de código abierto en Java de la opción GameStream de NVIDIA, usado por la consola NVIDIA Shield, que permite el streaming de tus juegos de Steam desde tu PC hacia otro dispositivo con Windows,Linux o MAC(OS X).


**Caracteristicas De Moonlight en Recalbox :**

Stream Juegos en tu red local

Soporta hasta 4 jugadores

Resolucion hasta 1080p/60fps

Descodificacion H264 Acelerada por hardware en Raspberry Pi

Soporta Teclado y Raton

Soporta "GeForce Experience 2.11"


**Requisitos**

Recalbox y requisitos de PC para disfrutar de Moonlight:

Un controlador configurado en EmulationStation

Cuenta de Steam (opcional) o Juegos soportados (ver https://shield.nvidia.com/game-stream)

Una Tarjeta Grafica nVidia con soporte para Shield (ver http://www.geforce.com/geforce-experience/system-requirements)

Una conexion cableada, por Wifi, funciona, pero no ofrece una gran experiencia


**#2. Configuracion Moonlight para Version >= 4.0.0 beta1**

Recalbox 4.0.0 introduces new features for Moonlight :

Configuración automatica para controladores en moonlight

Configuracion sencilla :No necesitas especificar la IP del Host

La configuracion de moonlight se puede modificar en: /recalbox/share/sysem/configs/moonlight/moonlight.conf. O a través de la red local en : \Recalbox\User Data\system\configs\moonlight\moonlight.conf

**Notas importantes :**
Si tienes problemas con el emparejado : delete /recalbox/share/system/configs/moonlight/keydir, despues desde el PC desincroniza todos los dispositivos en GFE, entra en tu cuenta NVidia, y prueba a emparejar de nuevo

Configuración Del Controlador : Si tu controlador no responde como quieres en moonlight, puedes remapear los controles EmulationStation y prueba de nuevo

**Ahora estas listo para configurar Recalbox para hacer streaming de juegos :**

Quitar EmulationStation (tambien puedes conectarte por SSH o presionando F4)
Logueate como root (user: root // passwords: recalboxroot)
`cd /recalbox/scripts/moonlight`
Asegurate de que solo el dispositivo compatible al que te quieres conectar esta disponible en la red
`run ./Moonlight.sh pair`
introduce la clave de 4 digitos que te ha aparecido en el pc, despues ejecuta:
`run ./Moonlight.sh init` para crear los roms links en EmulationStation y hacer el scraping de tus juegos
reinicia EmulationStation y disfruta de Moonlight!

**Paso opcional solo si tienes otro PC compatible con moonlight :**

Edita: /recalbox/share/sysem/configs/moonlight/moonlight.conf

Borrar la # delante de #address =

Añade la IP del PC. Ex : address = 192.168.0.12

Guarda el archivo

De momento Recalbox solo se puede conectar a un Host, es posible que en proximas versiones, permita conectarse a mas Host.

Traducido de la pagina Wiki en [https://github.com/recalbox/recalbox-os/wiki/Setup-moonlight-(EN)](Ingles)

Comprobado el correcto funcionamiento en Recalbox 4.0.2 y Recalbox 4.1 Beta