La recalbox partage sur le réseau un répertoire nommé `system`.
Ce dernier contient un fichier portant le nom de `recalbox.conf`.

Ce fichier est localisé ici : /recalbox/share/system/recalbox.conf

Il vous permet de modifier quelques options non disponibles dans emulationstation.

Ce qui est disponible :
- cacher kodi dans emulationstation
- lancer kodi au démarrage du système
- activer les pilotes de joysticks GPIO comme mk_arcade, marqs DB9 et gamecon
- saisir la clé et SSID du wifi
- définir la sortie audio
- définir la langue (écrase les réglages emulationstation)
- définir l'agencement du clavier (fr, us, de, etc.)

Il suffit de retirer le ; devant les options que vous souhaitez activer, et modifier la valeur correspondant à ce que vous avez besoin.

Voici le fichier par défaut :


```
# WARNING - THOSES VARIABLE OVERRIDE EMULATIONSTATION SETTINGS.

# System Variable
# You can configure your recalbox from here
# To set a variable, remove the first ; on the line


# ------------ A - Kodi ----------- #
## Show or hide kodi in emulationstation
;enable_kodi=1
## Start kodi at launch
;kodi_at_start=0



# ------------ B - Wifi ------------ #
## Set direclty your wifi key and ssid here
;wifi_ssid=new ssid
;wifi_key=new key



# ------------ C - Audio ------------ #
## Set the audio output
## select between auto, hdmi, jack
;audio_output=auto



# ------------ D - Controllers ------------ #
## If one of the enable_[controller] is set to 1, set the other to 0

## GPIO Controllers
## enable controllers on GPIO (mk_arcard_joystick_rpi)
;enable_mk_gpio=1
## mk_gpio arguments (map=1 for only one gpio controller)
;mk_gpio_args=map=1,2


## DB9 Controllers
## enable db9 drivers
;enable_db9=1
## db9 arguments
;db9_args=map=1

## gamecon controllers
## enable gamecon controllers,
;enable_gamecon=1
## gamecon_args
;gamecon_args=map=1

# ------------ E - Language and keyboard ------------ #
## Set the language of the system : fr_FR, en_US, en_GB, de_DE etc...
;language=en_US
## set the keyboard layout : fr, us, de etc... (see in /usr/share/keymaps/)
;kb_layout=us
```



