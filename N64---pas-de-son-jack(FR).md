Si vous utilisez la prise jack de votre rpi

Editer le fichier `/recalbox/configs/mupen64/mupen64plus.cfg`

Modifier la ligne

```shell
# Audio output to go to (0) Analogue jack, (1) HDMI
OUTPUT_PORT = 1```

En :

```shell
# Audio output to go to (0) Analogue jack, (1) HDMI
OUTPUT_PORT = 0```


Enregistrer et rebooter votre rpi.

Le son devrait être disponible.
