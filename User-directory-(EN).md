[Recalbox >= 4.0.0]

Recalbox is customizable by editing the User directory.

This directory can be internal (on the sd card) or on an external device (usb key) in the recalbox directory.

This directory is available :
- Via Samba (Windows share) on smb://recalbox.local/user data (\\\\recalbox.local/user data)
- Via ssh (/recalbox/share) or directly by plugging the sd card or the external device on a computer

# Structure of the user directory
All these directories and files are not present by default in your user directory.

Create them if you want to customize them.

<pre>
bios
cheats
extractions
kodi 
roms
   /snes
   /...
saves
screenshots
shaders
system
   /bluetooth
   /configs
   /logs
   /recalbox.conf
   /upgrade
   /ssh
   /.config
   /.emulationstation
      /es_input.cfg
      /es_settings.cfg
      /es_systems.cfg
      /themes
   /.kodi
   /.ssh
</pre>

# Usage
The system directory is the directory which is used when the file is missing in your user directory or to initialize your user directory if files are missing.

The system directory has the same structure as the user directory allowing you to easily use it to copy files if required.

The system directory is available :
- Via Samba (Windows share) on smb://recalbox.local/system data (\\\\recalbox.local/system data)
- Via ssh (/recalbox/share_init)

| Directory or file | Usage | Initialisation on the user directory |
| :--------------: | :--------------: | :--------------: |
| bios | Emulation bios directory | copied
| cheats | Emulation cheats files | merged
| extractions | | copied
| kodi | Musics and videos | copied
| roms/snes(1) | Emulation system roms | copied
| saves | Emulation saves | copied
| screenshots | Emulation screenshots | copied
| shaders | Shaders | system
| system/bluetooth | Bluetooth associated devices | copied
| system/configs | Emulation and kodi automatic configurations | best for Kodi, copied for others
| system/logs | Recalbox logs | copied
| system/recalbox.conf | Recalbox configuration file | copied
| system/upgrade | Place for boot and root.tar.xz for upgrade | created when needed
| system/ssh | Recalbox ssh server side key | copied
| system/.config | Applications configurations (lirc) | copied
| system/.emulationstation/es_input.cfg | Joystick configurations | copied
| system/.emulationstation/es_settings.cfg | EmulationStation configuration | copied
| system/.emulationstation/es_systems.cfg | Recalbox emulator definition | best
| system/.emulationstation/themes | EmulationStation themes | merged
| system/.kodi | Kodi files | copied
| system/.ssh | Ssh client side key | copied

(1) When new systems are available, the new directory is created. If you want to reset the roms for a system, delete the directory and reboot.

copied : at boot time, if the directory doesn't exist, it is created from the system directory. You can delete it to reinitialiaze it. Note that almost all copied directories are empty or just contain a readme file.

merged : both directories, user and system are visible

system : the feature is not complete. The shader customisation is still not possible. Only the system directory is considered.

best : use the user directory if it exists or fall back to the system directory.

Merged and best allows the Recalbox developers to upgrade system files. However, it is not always wanted or possible without great amount of work.


