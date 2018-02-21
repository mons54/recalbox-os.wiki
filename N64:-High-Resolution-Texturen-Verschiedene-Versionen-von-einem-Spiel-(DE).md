## Information:
In der [ersten Anleitung](https://github.com/recalbox/recalbox-os/wiki/N64%3A-High-Resolution-Texturen-%28DE%29) hast du gelernt, wie du mit Hi-Res Texturen spielen kannst.

## Allgemein:
Für manche Spiele wurden verschiedene Hi-Res Texturen erstellt.
Möchtest du verschiedene Versionen von einem Spiel nutzen gibt es ein Problem, denn die Ordner- und Dateinamen der Texturen sind meistens gleich.
In dieser Anleitung wird beschrieben, wie du verschiedene Texturen für ein Spiel erstellen kannst.

## Was wir machen:
Wir ändern für jede Hi-Res Version den internen Namen des Roms.   
Dann benennen wir den Ordner und Ordnerinhalt der Hi-Res Texturen um.   
    

## Was wir benötigen:
Ein Programm zum editieren des internen Romnamen wie z.B. _N64 Rom Renamer by Einstein II._ (google ist dein Freund).   
Zusätzlich benötigst du ein Programm zum Massenumbenennen von Dateien (z.B. AntRenamer unter Windows).   
In dieser Anleitung wird mit Better Rename (MAC OSX) gearbeitet.   

## Los geht`s:

#### Editieren des internen Romnamen:
- Öffne N64 Rom Renamer als Administrator (anders hat es bei mir nicht funktioniert).

![](https://cloud.githubusercontent.com/assets/21189571/24708781/34a419e8-1a18-11e7-8751-c46bc0f495d0.png)

- Drücke F2 oder gehe zu Tools - Headereditor F2
- Bestätige die Warnung

![](https://cloud.githubusercontent.com/assets/21189571/24708944/ae3da576-1a18-11e7-9f43-0db16524c2f4.png)

![](https://cloud.githubusercontent.com/assets/21189571/24708984/d29d0af6-1a18-11e7-83cc-fc455245b885.png)

- Oben links drückst du auf das Ordnersymbol und wählst dein Rom aus (als Beispiel wird in der Anleitung Mario Kart 64 genommen)   

![](https://cloud.githubusercontent.com/assets/21189571/24709113/2c9691d0-1a19-11e7-8704-d9217ebf926a.png)

- Hier kannst du den internen Romnamen editieren.

##### Achtung
Der Romname darf nicht willkürlich lang sein.   
So wie es aussieht, muss man die komplette Länge (sprich Buchstaben/Zahlen und Leerzeichen) beibehalten.   
In diesem Fall kommen nach dem Wort MARIOKART64 noch neun Leerstellen.   

![](https://cloud.githubusercontent.com/assets/21189571/24709501/667ddcb8-1a1a-11e7-927f-e7b5276d766d.png)

- In diesem Beispiel löschen wir vier Leerstellen und ersetzen sie mit vier Buchstaben (SNES).   

![](https://cloud.githubusercontent.com/assets/21189571/24709636/d69617ae-1a1a-11e7-9ec6-5d9d43e1983b.png)

- Drücke auf Save changes und dann auf Back

Der interne Romname wurde erfolgreich geändert.   

An dieser Stelle schlage ich vor, das du den Dateinamen deines Roms auch direkt änderst (im Beispiel Mario Kart 64 SNES Edition.ext).   
Es kann sonst schnell zu Verwirrungen kommen, je nachdem wie viele Versionen erstellt werden.   
Der Dateiname ist uninteressant für Hi-Res Texturen.    


#### Editieren der Ordner und Dateien:

Die (Beispiel) Ordnerstruktur des Hi-Res Ordners sieht folgendermaßen aus:

![](https://cloud.githubusercontent.com/assets/21189571/24709885/a5b8cdba-1a1b-11e7-9623-d0ee243b5af3.png)

Der Ordner und die darin befindlichen Dateien mit dem Namen MARIOKART64 sind nach Änderung des internen Romnamens jetzt natürlich falsch.   
Das wird jetzt korrigiert.   

- Öffne Better Rename
- Category: Text
- Action: Replace text

- Replace: MARIOKART64
- With: MARIOKART64SNES

![](https://cloud.githubusercontent.com/assets/21189571/24710019/1caa6e4c-1a1c-11e7-82da-1b7ddfa3d05d.png)

Nach dem Umbenennen sollte der Ordner und die Dateien vorsichtshalber kontrolliert werden.   
Wenn alles in Ordnung ist kann der Ordner kopiert werden.   

##### Zur Sicherheit:   
Alter Ordnername: MARIOKART64     
Alte Dateien innerhalb des Ordners: MARIOKART64#......   

Neuer Ordnername: MARIOKART64SNES    
Neue Dateien innerhalb des Ordners: MARIOKART64SNES#...    


### Geschafft


Befolge diese Anleitung für jede gewünschte Version deines Spiels