# 1 - Intro

Le pilote est conçu pour être utilisé avec les manettes de jeux rétro connectés aux GPIO du Raspberry Pi. Jusqu'à 4 manettes peuvent-être utilisés en même temps s'ils sont du type suivant :
* Manette NES
* Manette SNES
* Manette PSX / PS2
* Manette N64
* Manette Gamecube
<br><br>
Le pilote est basé sur celui de Gamecon mais il utilise des paramètres et des sorties (pinout) différents. Il n'y a donc aucune garantie que cela fonctionne et vous le faites à vos risques et périls.

# 2 - Connecter les manettes
Les PINS P1-01 et P1-06 sont utilisés pour l'alimentation en 3.3V et la masse. Elles sont communes à l'ensemble des manettes connectées sur GPIO. Même si les manettes SNES / NES fonctionnent en 5V de manière nominale, elles devraient fonctionner en 3.3V. Il n'y a donc PAS besoin d'utiliser un convertisseur sur les PINS de données. L'intensité maximale (50mA) du Raspberry devrait être suffisante pour alimenter 4 manettes sur GPIO. Cependant vous devez utiliser une alimentation pour Raspberry performante (type 2.1A) pour éviter toute chute de tension non voulue.
<br><br>
Les PINS de données P1-03,05,07,26 (GPIO0, GPIO1, GPIO4 and GPIO7) sont indépendantes les unes des autres et chaque manette en utilise une PIN unique.<br>
NOTE: Les PINS P1-03 & P1-05 correspondent à GPIO2 & GPIO3 sur les cartes rev.2. Cela doit être pris en compte pendant le chargement du module comme expliqué dans la section 3.
<br><br>
Les PINS P1-19 & P1-23 (GPIO10 & 11) sont les PINS de signal communes à toutes les manettes NES / SNES.<br>
Les PINS P1-08, P1-10 & P1-12 (GPIO14, 15 & 18) sont les PINS de signal communes à toutes les manettes PSX / PS2.

## 2.1 Manettes NES / SNES
| PIN RASPBERRY | PIN manette SNES| PIN manette NES  |
| -------------- |:-------------------:|:------------------:|
| P1-01 (3.3V)   | 1 (power - 5V)      | 1 (power - 5V)     |
| GPIO10	 | 2 (clock)           | 5 (clock)          |
| GPIO11         | 3 (latch)           | 6 (latch)          |
| GPIOXX         | 4 (data)            | 7 (data)           |
| P1-06 (GND)    | 7 (ground)          | 4 (ground)         |
<br>
**PINOUT NES et SNES**<br>
![snes nes pinout](https://i.warosu.org/data/vr/img/0027/22/1444150264652.png)<br><br>
Les GPIOXX sont les PIN de données indépendantes. Voir la section 3 pour selectionner le bon GPIO à utiliser.

## 2.2 Manettes N64
![](http://s.hswstatic.com/gif/n64-pinout.gif)<br>

## 2.3 Manettes Gamecube
| PIN RASPBERRY        | PIN manette GAMECUBE  |
| -------------- |:------------------------:|
| P1-01 (3.3V)   | 6 (power/3.43V)          |
| GPIOXX         | 3 (data)                 |
| P1-06 (GND)    | 2&5 (gnd)                |

Les GPIOXX sont les PIN de données indépendantes. Voir la section 3 pour selectionner le bon GPIO à utiliser.

## 2.4 Manettes PSX / PS2
| PIN RASPBERRY        | PIN manette PSX / PS2    |
| -------------------- |:------------------------:|
| P1-01 (3.3V)         | 5 (VCC)                  |
| GPIO14               | 2 (Command)              |
| GPIO15               | 6 (ATT)                  |
| GPIO18               | 7 (CLK)                  |
| GPIOXX               | 1 (Data)                 |
| P1-06 (GND)          | 4 (ground)               |

Les GPIOXX sont les PIN de données indépendantes. Voir la section 3 pour selectionner le bon GPIO à utiliser.

![](http://www.geocities.ws/digitan000/Hardware/22/pinout.gif)