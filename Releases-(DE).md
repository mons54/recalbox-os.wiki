## Verzweigungen
Die recalbox-buildroot GIT Verzweigungen sind folgendermassen aufgebaut:
- Der **unstable**-Zweig für eine Version ist die aktuellste Version. Der neue Code wird auf diesen Zweig geschoben.
- Wenn eine Version **stable** – Status bekommt, wird sie in das jeweilige Verzeichnis verschoben und bekommt eine neue Bezeichnung z.B. _4.0.0_.  

## Versionen und Veröffentlichungen
- Die **_unstable_**-Versionen (Instabil) werden auf dem aktuellen _unstable_ Zweig erzeugt.
- Die **_stable_**-Abbilder (Stabil) werden mit einem _unstable_-Abbild erzeugt, welches ein geeigneter Kandidat für eine stabile Veröffentlichung ist.

## Recalbox-Updates
Die Updates für recalboxOS können über eine von zwei Ebenen vorgenommen werden. Dazu muss der Parameter `updates.type` der `recalbox.conf` – Datei folgendermassen konfiguriert werden:
- `stable` oder
- `unstable`

## recalbox-Archiv
Das Archiv http://archive.recalbox.com/4/ ist momentan nicht vollumfänglich erreichbar.  
  
Über https://archive.recalbox.com/updates/v1.0/unstable können zurzeit die neuesten Unstable-Builds heruntergeladen werden für folgende Hardware:  
  
* Raspberry Pi 1
* Raspberry Pi 2
* Raspberry Pi 3
* PC 64 bit
* PC 32 bit
* Odroid XU4
* Odroid C2  
  
Sobald das recalbox-Archiv wieder uneingeschränkt verfügbar ist, wird dieser Artikel aktualisiert.