Seit _**recalboxOS**_ 4.0.0 ist die Systempartition nur lesbar (read-only).

Um trotzdem Änderungen an der Partition machen zu können, gibt man via [SSH](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29) folgendes ein:

Für die Boot-Partition: `mount -o remount,rw /boot`

Für die System-Partition: `mount -o remount,rw /`


Beim nächsten Neustart ist die Systempartition erneut nur lesbar (read-only).