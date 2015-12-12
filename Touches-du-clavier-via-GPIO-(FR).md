Recalbox comporte le module retrogame sous le nom de **recalbox-retrogame** qui se trouve dans `/usr/bin/recalbox-retrogame`.

Ce module va permettre d'utiliser les GPIO afin de reproduire le comportement d'un vrai clavier USB sous Recalbox.

_**Attention : Ne fonctionne que si on retrouve la ligne `controllers.gpio.enabled=0` dans recalbox.conf**_

## Exemples

- Si vous voulez intégrer un Raspberry pi dans une vieille console et réutiliser les boutons de la façade (ex: PAUSE/SELECT d'une Atari 7800)
- Câbler sur une borne d'arcade, un bouton  qui aura le même comportement que la touche Echap d'un clavier
- Ou tout simplement réussir à se passer d'un vrai clavier...

## Pinout

- [Raspberry Pi 2/B+/A+](https://github.com/ian57/Recalbox-Retrogame-2Players-Pi2#pinout-mapping)

## Installation

### Câblage

Il faut utiliser des boutons poussoir (qui remonte après un appui) et relier un borne à une masse (GROUND) et l'autre borne à un GPIO.

### Script

Afin de lancer automatiquement le module au démarrage de Recalbox il est important d'ajouter un script.
