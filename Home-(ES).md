# ¡Bienvenido al wiki de recalbox-os!

## Introducción
**recalboxOS** es el sistema operativo del proyecto recalbox,
una consola de emulación lista para usar basada en Raspberry Pi. Desde la versión 4.1, Recalbox también soporta las placas Odroid XU4 y C2, así como PC (32 y 64 bits)
Visita http://www.recalbox.com para obtener más información.

**recalboxOS** utiliza muchos componentes impresionantes y ya existentes: [EmulationStation2](https://github.com/Aloshi/EmulationStation) como interfaz, [piFBA](https://github.com/digitalLumberjack/pifba) y [Retroarch](https://github.com/libretro/RetroArch) como emuladores y [RaspberryPI NOOBS](https://github.com/raspberrypi/noobs) como sistema de instalación/recuperación.

**recalboxOS** se puede resumir en una sola palabra: FÁCIL. Queremos proporcionar un sistema muy amigable. Sin configurar archivos ni terminales SSH. Instalar y jugar. 
Pero también incluimos un archivo de configuración todo en uno llamado [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28ES%29) para poder ajustar todos los emuladores.

### CARACTERÍSTICAS ###

- Soporte para Atari 2600, Atari 7800, NES, Game Boy, Game Boy color, Game Boy Advance, Super Nintendo, Famicom Disk System, Master System, Megadrive (Genesis), Gamegear, Game and Watch, Lynx, NeoGeo, NeoGeo Pocket, FBA (algunas ROMs), iMame4all (algunas ROMs), PCEngine, Supergrafx, Amstrad CPC, MSX1/2, ZX Spectrum, PSX, Sega Cd, Sega 32X, Sega SG1000, Playstation, ScummVM, Vectrex, VirtualBoy y Wonderswan. Mira [aquí](https://github.com/recalbox/recalbox-os/wiki/Board-Compatibility-(EN)) para obtener más detalles.
- Construido con buildroot, el sistema de archivos raíz tan solo ocupa 200MB comprimido.
- Sistema de recuperación basado en NOOBS: reinstala directamente desde tu tarjeta SD o descarga la última versión de la red.
- Soporte para Wifi.
- Actualización en linea.
- Acceso por red a los directorios de roms, capturas de pantalla, partidas salvadas y configuración (via SAMBA o interfaz Web)
- Configuración de controladores en el interfaz: Configura una vez, juega cuando quieras.
- Soporte incluido para mandos PS3, Xbox360, 8BitDo y Bluetooth (emparejar y jugar)
- Controladores GPIO incluidos para mandos arcade, NES, SNES Megadrive, PSX y XinMo 2 players.
- Soporte para [Miroof's Virtual Gamepad](https://github.com/miroof/node-virtual-gamepads) (usa tu teléfono como mando)
- Interfaz basado en el gran EmulationStation2 de Aloshi.
- Música de fondo en la interfaz.
- Gestión de favoritos (selecciona tus juegos favoritos y oculta el resto)
- Francés, inglés, español, alemán, italiano y portugués, y en el futuro más traducciones con tú ayuda.
- Versión optimizada de FBA con soporte para cuatro jugadores.

Siguiente : [[Instalación|Instalación-(ES)]]