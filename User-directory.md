[Recalbox >= 4.0.0]

Recalbox is customizable by editing the User directory.

This directory can be internal (on the sd card) or on an external device (usb key) in the recalbox directory.

This directory is available :
- Via Samba (Windows share) on smb://recalbox.local/user data (\\\\recalbox.local/user data)
- Via ssh (/recalbox/share) or directly by plugging the sd card or the external device on a computer

# Structure of the user directory
All these directories and files are not present by default on your user directory.

Create them if you want to customize them.

<pre>
bios
cheats
   /cht
   /custom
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

The system directory has the same structure as the user directory allowing you to easyly use it to copy files if required.

The system directory is available :
- Via Samba (Windows share) on smb://recalbox.local/system data (\\\\recalbox.local/system data)
- Via ssh (/recalbox/share_init)

| Directory or file | Usage | Initialisation on the user directory |
| :--------------: | :--------------: | :--------------: |
| bios | Emulation bios directory | copied

copied : at boot time, if the directory doesn't exist, it is created from the system directory.
