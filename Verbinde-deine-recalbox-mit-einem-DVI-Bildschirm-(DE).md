Du möchstest deine Recalbox an einen DVI Bildschirm anschließen, bekommst aber nur ein schwarzes Bild?

[Bearbeite einfach die config.txt](https://github.com/recalbox/recalbox-os/wiki/%C3%84ndern-der-config.txt-Datei-%28DE%29), kommentiere diese Zeile

    hdmi_drive=2

mit einem `#` aus :  

    #hdmi_drive=2


In recalbox ist die `/boot` Partition ab Version 4.0.0 aufwärts nur mit Leserechten gemountet.
Bevor du also die `config.txt` editieren kann, musst du die Partition mit Leserechten einhängen.
Verschaffe dir dafür [root Rechte](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29) und tippe folgendes Kommando in die Commandline:

    mount -o remount, rw /boot