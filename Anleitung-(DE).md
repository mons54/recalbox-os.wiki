# recalbox 3.3.X
## Anleitung V1.0.2

![](http://blog.recalbox.com/wp-content/uploads/2015/01/retrobox-etiquette.png)

http://www.recalbox.com

- I - [Erstmalige Benutzung](#first-use)
- II - [Konfiguration](#configuration)
 - A - [Controller](#controllers)
   - 1 - [PS3 Controller](#ps3controllers)
    - 2 - [XBox 360 Controller](#xboxcontrollers)
    - 3 - [Bluetooth Controller hinzufügen](#btcontrollers)
    - 4 - [Controller konfigurieren](#configurecontrollers)
    - 5 - [Button-Belegung](#btnmapping)
    - 6 - [Tastatur-Belegung](#keyboardmapping)
    - 7 - [GPIO Controller](#gpiocontrollers)
    - 8 - [Virtual Gamepads](#virtualgamepads)
 - B - [System-Einstellungen](#system-settings)
- III - [EmulationStation](#es)
 - A - [Präsentation](#es-pres)
 - B - [Einstellungen](#es-settings)
   - 1 - [System-Einstellungen](#es-settings-sys)
    - 2 - [Spiel-Einstellungen](#es-settings-games)
    - 3 - [Controller-Einstellungen](#es-settings-controllers)
    - 4 - [Benutzeroberflächen-Einstellungen](#es-settings-ui)
    - 5 - [Sound-Einstellungen](#es-settings-sound)
    - 6 - [Netzwerk-Einstellungen](#es-settings-network)
 - C - [Steuerungen](#controls)
 - D - [Favoriten](#favorites)
 - E - [Scraper](#scrapper)
- IV - [Während des Spiels](#duringgame)
 - A - [Speichern](#duringgame-saves)
 - B - [Spezial-Funktionen](#duringgame-special)
- V - [Aktualisierungen](#updates)
- VI - [Network features](#network)
 - A - [Dein Spiel hinzufügen](#network-add)
 - B - [ScummVM Spiele](#network-scummvm)
 - C - [Screenshots](#network-screenshots)
 - D - [Sicher Deine Saves](#saves)
- VII - [Kodi Media Center](#kodi)
- VIII - [Problemlösungen](#trouble)
 - A - [Controller](#trouble-controllers)
 - B - [Sonstiges](#trouble-other)
 - C - [Hard Reset](#hard-reset)
 - D - [Root Zugang](#root-access)
- IX - [recalbox.conf](#recalbox.conf)


## Einleitung
recalbox ist ein System, dass Dir auf einfache Weise ermöglicht Retro-Spiele zu spielen.

Es läuft auf einem Einplatinencomputer namens Raspberry Pi und benutzt eine Reihe optimierter Emulatoren.

## <a name='first-use'></a>I - Erstmalige Benutzung
Benötigte Komponenten :
- Ein Raspberry Pi 1 oder 2
- Eine SD/microSD-Karte mit 16GB oder mehr
- HDMI-Kabel
- Ein micro USB Stromkabel **> 1.5A**
- Einen USB- oder einen Bluetooth-Controller

Siehe **[recalbox.com/diy](http://www.recalbox.com/diy)** für mehr Information über die Installation.

Nach der [[Installation|Installation-(DE)]], ist das erste was Du zu tun hast, Deine recalbox mit dem Fernseher über das HDMI-Kabel zu verbinden.

Um die recalbox einzuschalten, stecke einfach das USB Power Kabel ein.

Viele Controller sind gleich einsatzbereit, aber wenn Du direkt einen USB Controller konfigurieren willst, stecke eine USB Tastatur ein und siehe [USB-Controller hinzufügen](#configurecontrollers)

Um das System herunterzufahren : drücke den Start Knopf und wähle "BEENDEN" und "SYSTEM HERUNTERFAHREN" aus.  
Danach kannst Du das Stromkabel abstecken.

## <a name='configuration'></a>II - Konfiguration

### <a name='controllers'></a>A - Controller
_PS3 DualShock_ und _Xbox 360_ Controller werden kabellos unterstützt. Viele **USB-** und **Bluetooth-** Controller werden ebenso unterstützt. Für mehr Informationen siehe in der [Peripherie Kompatibiliätsliste](https://github.com/digitalLumberjack/recalbox-os/wiki/Peripherie - Kompatibilität-%28DE%29)

#### <a name='ps3controllers'></a>1 - PS3 Controller
Um einen kabellosen PS3 Controller benutzen zu können, benötigst Du einen Bluetooth Dongle.
Du kannst den Sixaxis nicht am RPi laden, sondern musst die Controller direkt am USB Strom laden.  
Steck den Controller an die recalbox **nur** um den Controller mit Deiner recalbox zu verbinden.  
Um einen PS3 Controller zu verbinden, steck ihn an die recalbox und **warte 10 Sekunden**. Jetzt kannst Du den Controller abstecken und den "Home" Button drücken.

Für asiatische Versionen des PS3 DualShock 3 Controllers (wie GASIA oder SHANWAN) siehe [[PS3 Controller Treiber|PS3-controllers-drivers-(DE)]]

#### <a name='xboxcontrollers'></a>2 - XBox 360 Controller
XBox 360 Wireless Controller benötigen einen speziellen Wireless Empfänger.  
Falls Du einen kabelgebundenen oder kabellosen Xbox 360 Controller hast, aktiviere [xboxdrv in recalbox.conf](https://github.com/digitalLumberjack/recalbox-os/wiki/recalbox.conf-%28DE%29) um die bestmögliche Unterstützung zu erhalten.

Anschliessend bei angestecktem Controller oder Wireless Empfänger einen Neustart durchführen.

#### <a name='btcontrollers'></a>3 - Bluetooth Controller hinzufügen
Um einen Bluetooth Controller hinzuzufügen, versetze Deinen Controller in den "Pairing" Modus.  
Dann gehst Du mit dem Start Button oder der Tastatur in das Menü und wählst **Controller-Einstellungen** aus. 

Wähle **Einen Bluetooth Controller verbinden**:  
[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/bluetooth-pair-350px.jpg)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/bluetooth-pair.jpg)

Es erscheint eine Liste mit erkannten Controllern, einfach Deinen auswählen und schon ist er verbunden ! Jetzt kannst Du ihn konfigurieren, wenn es nicht eh schon ein untertützter Controller ist !

Für **8bitdo** Benutzer, siehe [[8bitdo auf der recalbox|8bitdo-on-recalbox-(DE)]]. 


#### <a name='configurecontrollers'></a>4 - Controller konfigurieren
Du kannst USB Controller zu recalbox hinzufügen.

Die meisten Modelle sind kompatibel, siehe [Peripherie Kompatibilitätsliste](https://github.com/digitalLumberjack/recalbox-os/wiki/Peripherie - Kompatibilität-%28DE%29)


Nachdem Du Deinen USB Controller eingesteckt hast oder Deinen Bluetooth Controller verbunden hast, drück START mit einem bereits konfiguriertem Controller (oder ENTER auf der Tastatur) und wähle "EINGABEN KONFIGURIEREN" aus.

Dann den Anweisungen folgen. 

Der letzte Button, der **HOTKEY** ist ein Button, der verschiedene Button-Kombinationen aktiviert (siehe [Spezial Eingaben]()). Für Diesen wird empfohlen **L3** (der Analog Stick Klick auf dem DualShock) oder _**SELECT**_ zu benutzen.  

Button Namen basieren auf dem Super Nintendo Controller :  
![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/snes-controller.jpg)

Die L und R Buttons (mit L2 R2 L3 R3) basieren auf den Playstation Controllern.


Buttons die Du nicht hast kannst Du umgehen, indem Du einen Button 2 Sekunden lang gedrückt hälst.


Zurück im Konfigurations-Bildschirm, kannst Du den Controller einem Spieler zuweisen. _Dein Controller ist nun konfiguriert !_


#### <a name='btnmapping'></a>5 - Button-Belegung

Bei Controllern mit 6 Buttons (SNES, PSX, Arcade, etc.) sind die Buttons schon so belegt, das sie mit dem Original Controller übereinstimmen.   
Bei Controllern mit 2 Buttons (NES, PCengine, GameBoy, etc.) sind die belegten Buttons B und A.

#### <a name='keyboardmapping'></a>6 - Tastatur-Belegung
Solltest Du mit der Controller-Konfiguration nicht zurechtkommen oder Du willst einfach keinen Controller einrichten, kannst Du eine USB Tastatur an die recalbox einstecken.
Entertaste ist **START**, Leerstaste (Space) ist **AUSWÄHLEN**, Q ist **ZURÜCK**, S ist **OK**

#### <a name='gpiocontrollers'></a>7 - GPIO Controller
Du kannst Deine Arcade Joysticks und Buttons direkt mit Raspberry GPIOs verbinden. Siehe [[GPIO Controller|GPIO-Controller-(DE)]]

Du kannst Original Controller von PSOne, NES, SNES, Megadrive und Andere verbinden. Siehe [[DB9 und Gamecon Controller|DB9-und-Gamecon-Controller-(DE)]]


#### <a name='virtualgamepads'></a>8 - Virtual Gamepads
Mit Miroof's [Virtual Gamepads](https://github.com/miroof/node-virtual-gamepads) kannst Du bis zu 4 Controller über Dein Smartphone hinzufügen ! 
Du brauchst einfach nur den Internet Browser auf Deinem Smartphone starten und die recalbox IP mit Portweiterleitung (Port=8080) eingeben. Die recalbox IP findest Du im Menü Einstellungen [NETZWERK-EINSTELLUNGEN](#user-content-6---network-settings)

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/virutalgamepad_touch_zones-350px.png)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/virutalgamepad_touch_zones.png)

Für weitere Informationen siehe [[Virtual Gamepad|Virtual-Gamepad-(DE)]]

### <a name='system-settings'></a>B - Systemeinstellungen
Es gibt zwei Wege Deine recalbox zu konfigurieren. Das Front-End von EmulationStation bietet viele Möglichkeiten zur Konfiguration. Siehe [EmulationStation Einstellungen](#es-settings)

Aber wenn Du jeden einzelnen Emulator konfigurieren willst, solltest Du einen Blick hierauf werfen **[[recalbox.conf|recalbox.conf-(DE)]]**


## <a name='es'></a>III - EmulationStation

### <a name='es-pres'></a>A - Presentation

Startest du deine Realbox, öffnet sich die Emulationstation.
Von hier aus kannst du deine vorhandenen Systeme (Emulatoren) auswählen, Spiele öffnen oder weitere Einstellungen im Menü vornehmen.

Als erstes öffnet sich der Systembildschirm der Emulationstation:

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/emulationstation-350px.jpg)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/emulationstation.jpg)

Er zeigt der alle bisher vorhandenen Emulatoren.

### <a name='es-settings'></a>B - Einstellungen

Um Systemeinstellungen vorzunehmen, drücke Start. 
 
[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/settings-350px.jpg)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/settings.jpg)

#### <a name='es-settings-sys'></a>1 - SYSTEM EINSTELLUNGEN

Von hier aus gelangst du nun in folgende Einstellungen: **system information**, **language selection**, **overclock settings**, **updates settings** and **kodi settings**.
  
Auch dein RPi1 kannst du hier übertakten. Die Reihenfolge der Geschwindigkeit lautet:
*NONE* < *HIGH* < *TURBO* < *EXTREM* 

Im Extremfall führt das übertakten zum Garantieverlust des Raspberrys aber **es ist der einzige Weg** alle Emulatoren auf deinem RPi1 zum laufen zu bringen.
Wenn du dein N64 System emulieren möchtest, empfiehlt es sich auch das RPi2 zu übertakten.

#### <a name='es-settings-games'></a>2 - GAME SETTINGS
Hier können folgende Spiel Einstellungen vorgenommen werden : **video ratio** (16/9, 4/3), **image smooth** and **rewind**  
Die **rewind** Einstellung erlaubt es dir, die Zeit in Spielen zurück zu drehen.

:warning: Es kann vorkommen das diese Einstellung manche Emulatoren verlangsamt (SNES, PSX).
 Aktivieren kann man dies hier: [[recalbox.conf|recalbox.conf-(EN)]]

#### <a name='es-settings-controllers'></a>3 - CONTROLLER Einstellungen
Hier können Controller Konfigurationen vorgenommen werden.

#### <a name='es-settings-ui'></a>4 - UI Einstellungen
Diese Einstellung erlauben es dir die Oberflächeneinstellungen der Emulationstation zu ändern.
Klicke: [[Overscan settings|Overscan-settings-(EN)]] für mehr Informationen.

#### <a name='es-settings-sound'></a>5 - SOUND Einstellungen
Aktiviere oder deaktiviere folgende Sounds: **Hintergund Sounds** in der Emulationstation, stelle **System Lautstärke** ein und wähle das **Ausgangsignal** (*auto*, *Klinke* oder *hdmi*)  
Wähle Klinke für einen Analogen Audioausgang.  

#### <a name='es-settings-network'></a>6 - Netzwerkeinstellungen

Hier kannst du WIFI aktivieren und den **Hostnamen** festlegen, sowie deine recalbox **IP** einsehen.
Trage die SSID deines Routers und des Netzwerkschlüssel mit einer Tastatur ein.
Wenn alle Daten korrekt sind wird dein WIFI aktiviert.  
Ein vorhandener Fehler verhindert die Eingabe einiger Buchstaben sowie Sonderzeichen. 
Falls dies der Fall sein sollte, trage die benötigten Daten in deine: [[recalbox.conf|recalbox.conf-(EN)]] Datei ein.


### <a name='controls'></a>C - Steuerung

**Grundsteuerung :**

A → Auswählen  
B → Zurück  
Y → Favorit  
X → Kodi öffnen  
Start → Menü  
Select → Optionen  
R → Nächste Seite  
L → Vorherige Seite  

Wählst du einen Emulator mit A aus, öffnet dieser sich und zeigt alle vorhandenen Spiele an.

### <a name='favorites'></a>D - Favoriten
Kennzeichne ein Spiel als Favorit indem du den Y Button drückst.
Dieses erscheint nun an oberster Stelle der Spieleliste und ist mit einem ☆ Gekennzeichnet.
Um die Favoriten zu speichern, starte das system über die Emulationstation neu.
### <a name='scrapper'></a>E - Scraper
Mit Scraper bekommst du für jedes vorhandene Spiel Zusatzinformationen sowie Covers. Diese werden dir neben deiner Spieleliste aufgezeigt. Um Scraper zu aktivieren, drücke **START** Navigiere zu **SCRAPPER**. Folge danach den Anweisungen.



## <a name='duringgame'></a>IV - Während des Spieles

### <a name='duringgame-saves'></a>A - Speichern

Emulatoren bringen eine nützliche Funktion mit sich: Speicherstände. Diese erlauben es dir an jedem Punkt des Spieles zu speichern und diesen wieder zu laden.

Mit dieser speicherfunktion verpasst du nie wieder Speicherpunkte!
Wechselst du den Speicherplatz kannst du mehr als einen Speicherstand sichern.

Möchtest du dein Spiel speichern drücke: **Hotkey** + **Y**


### <a name='duringgame-special'></a>B - Spezialbefehle
Während des Spielens sind spezielle Befehle möglich.  

Drücke den **Hotkey** auf dem Controller und einer der folgenen Knöpfe:

Y → Spielzustand speichern  
X → Spielzustand laden  
Start → Beenden  
B → Menü  
Up → Speicherplatz wählen -1  
Down → Speicherplatz wählen +1  
L1 → Screenshot (Bildschirmfoto)  
Right → Spielgeschwindigkeit erhöhen  
Left → Zurückspulen (falls aktiviert in den Optionen)  

Drücke Select um einen Kredit in FBA und Mame hinzuzufügen.
Falls dein Hotkey in Mame Select ist, musst du R1 + Start drücken um das Spiel zu beenden (da Select bereits belegt ist um Münzen zu erhalten). 

Du kannst das Retroarch Konfigurationsmenü öffnen indem du den *Hotkey* + *B* drückst. Wenn du Retroarch konfigurieren und speichern willst, kannst du „Einstellungen speichern beim Beenden“ (Save Settings on Exit) wählen im Retroarch Menü. Dies führt dazu, dass deine gesamte Konfiguration die zu im rgui vorgenommen hast gespeichert wird.


### <a name='updates'></a>V - Updates
The recalbox update can be done in the frontend menu. Configure the wifi or plug an ethernet cable on the recalbox, press Start and select "SYSTEM SETTINGS" with A, then "UPDATES" and "START UPDATE".

After the update, the system will reboot.


## <a name='network'></a>VI - Network features
If you configured the wifi or plugged an Ethernet cable on the recalbox, it shares files on your local network. On your computer, got to Network on Windows explorer, and select the recalbox :

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/recalbox-network1-350px.jpg)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/recalbox-network1.jpg)

If you don't see the recalbox in your network, try to type **\\\\RECALBOX** in the explorer address bar. If it doesn't work, go in the recalbox menu, __NETWORK SETTINGS__ and note the ip.
Then type your ip in the explorer address bar, for example **\\\\192.168.1.30**

You can access all recalbox shared folders :

[![](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/recalbox-network2-350px.jpg)](https://github.com/digitalLumberjack/recalbox-os/blob/master/wiki/images/recalbox-network2.jpg)


### <a name='network-add'></a>A - Add your games
Just copy the files in the corresponding folder. You can use either *.zip* files or uncompressed roms.

Don’t hesitate to talk about your favorite games in the recalbox forum !
http://blog.recalbox.fr/forums/

### <a name='network-scummvm'></a>B - Scummvm games
When you add a Scummvm game, it must be an uncompressed folder. In this folder, you will have to add a single file, named [gameshortname].scummvm

You can find shortnames for all supported games at http://scummvm.org/compatibility/

For example, if you copied the folder "Broken Sword 1" in the scummvm directory. In this folder create a file nammed sword1.scummvm

Your game will appear in the frontend, and you will be able to change it's metadata if you want to display a good name. 

### <a name='network-screenshots'></a>C - Screenshots
Press Hotkey + L1 in emulators to take a screenshot. The png file is saved in the "screenshots" directory, you can access on the network.  
Share your best screenshots with us on http://blog.recalbox.com/forums/

### <a name='saves'></a>D - Save your saves
The *sauvegardes* folder share contains all saves and saved states. You can copy all the files if you want to secure them.

## <a name='kodi'></a>VII - Kodi Media Center
By pressing X button on your controller, you can launch Kodi Media Center, aka XBMC. You can also access Kodi by pressing start and launching it from the menu.

To quit Kodi, select "QUIT" in the program, and you will come back to recalboxOS.

## <a name='trouble'></a>VIII - Troubleshooting

### <a name='trouble-controllers'></a>A - Controllers :

- The PS3 controller is blinking but does not associate   
Plug a controller on the recalbox and wait 10 seconds. You can now unplug the controller and press the Home button.

- The PS3 controller seems dead  
You must reset the controller by pressing a little button behind the controller in a little hole, with a paperclip.

### <a name='trouble-other'></a>B - Other

- Black border, image too big  
Use your tv remote to find the image menu, and set the image size to *1:1 pixel* or *full*.  
If it doesn't work, try to activate the overscan in the recalbox menu **System Settings**.  
See [[Overscan settings|Overscan-settings-(EN)]] for more information.


- Black screen on PC monitor
If you have a black screen on PC monitor (hdmi or dvi) edit the config.txt file (MAJ at start) and remove the line hdmi_drive=2  
More info in [[Mini HowTo - Connect your recalbox to a DVI screen|Connect-your-recalbox-to-a-DVI-screen-(EN)]]  


### <a name='hard-reset'></a>C - Hard reset
- If you want to reset the system, plug an usb keyboard and press Shift at startup. You can reinstall recalboxOS from here. All your data will be erased.

### <a name='root-access'></a>D - Root Access
- Use the username `root` and the password `recalboxroot` 
- You can connect through ssh to the recalbox. 
- You can access a terminal by quitting emulationstation with F4 and then press ALT+F2.

More info in [[Mini HowTo - Root access on terminal|Root-access-on-terminal-(EN)]]  

## <a name='recalbox.conf'></a>IX - recalbox.conf
The file `recalbox.conf` shared in the samba `system` directory is used to modify other settings that will not appear in the frontend.
See [[recalbox.conf|recalbox.conf-(EN)]]