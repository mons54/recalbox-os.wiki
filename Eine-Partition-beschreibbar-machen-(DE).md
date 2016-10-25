Seit _**recalboxOS**_ 4.0.0 ist das System nur lesbar (read-only).

Um trotzdem Änderungen am System machen zu können, gibt man via [SSH](https://github.com/recalbox/recalbox-os/wiki/Root-Zugriff-auf-dem-Terminal-%28DE%29) folgendes ein:

Für die Boot-Partition: `mount -o remount,rw /boot`

Für die System-Partition: `mount -o remount,rw /`


Beim nächsten Neustart ist das System erneut nur lesbar (read-only).


### Mit WinSCP:

![winscp_60p](https://cloud.githubusercontent.com/assets/21189571/19683688/88a8c94c-9ab3-11e6-91d1-9574bfa4615f.png)