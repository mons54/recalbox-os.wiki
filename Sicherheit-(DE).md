Ab Version 4.0.0, ist Recalbox in der Standard-Konfigurationen nicht gegen Angriffe geschüzt.
In der Regel gilt:
* Verbinde Deine Recalbox nicht direkt mit dem Internet
* Sichere keine wichtigen Daten auf Deiner Recalbox
* Fertige regelmäßige Backups (Sicherungen) an
* Schalte Deine Recalbox zwischen Sitzungen auch mal aus

# Root Passwort

Recalbox kommt mit einem Standard root Passwort. Ab Version 4.0.0 ist es möglich das root Passwort zu ändern, indem Du folgende Kommandozeilen ausführst:
* Remount the / partition in read-write mode

    mount -o remount,rw /

* Change the root password

    passwd

Please note that you will have to redo this operation after an update, as updating the Recalbox overwrites files and reset the root password to its default value.
Version 4.1 and above should get rid of the default password.

# Network services

The Recalbox enables several services by default. While convenient, these are easy entry points for attackers. It is a good practice to disable any service you are not using by editing the 'Network' section of recalbox.conf

## Wifi

If you don't need any network connection or if you use a network cable, turn wifi off:

    wifi.enabled=0

Please note that Recalbox stores your wifi password in clear text in the field wifi.key, so make sure to clear this field when turning wifi off.
Version 4.1 shall not store the wifi password in clear text anymore.

## Samba

Samba is useful for file transfer from another computer. If you don't use this service, turn it off by using:

    system.samba.enabled=0

Version 4.1 should support password-protected Samba shares.

## Virtual Gamepads

Virtual gamepads enables you to use your phone or tablet as a gamepad. If you don't use these, turn off the service by typing:

    system.virtual-gamepads.enabled=0

# Recalbox Manager

Recalbox comes with a built-in webserver, running on port 80. This server lets you drag and drop files such as roms from your desktop to your recalbox and change the configuration. However, it's also a golden path for an attacker to own your box.
So if you don't use the Recalbox manager (for example, because you're fine with your config and set of roms, or if you use the samba share for rom upload), you can turn it off in the following way:

    system.manager.enabled=0


These steps should make your box (and by consequence all devices connected to the same network) a little bit more secure.