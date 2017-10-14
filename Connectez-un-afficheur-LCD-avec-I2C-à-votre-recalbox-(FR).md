## Prérequis

Un écran CLCD I2c comme le modèle Hd44780 en version A00 (support ascii + caractères japonais) ou A02 (support ascii + caractères européen)

<img src="http://i.imgur.com/YrDDhwUm.jpg">

## Installation

#### Branchement I2C sur GPIO Raspberry Pi 3

Connexion de l'I2c sur un raspberry pi 3

<img src="http://i.imgur.com/NKswbgr.png">

#### Activation de l'I2C dans recalbox

* Editez le fichier /etc/modules.conf
* Ajoutez à la fin du fichier
```
i2c-bcm2708
i2c-dev
```

* Editez le fichier /boot/config.txt
* Ajouter les lignes suivantes : 
```
#Activate I2C
dtparam=i2c1=on
dtparam=i2c_arm=on
```


* Editez le fichier /boot/cmdline.txt
* ajoutez à **la fin de ligne**
```
bcm2708.vc_i2c_override=1
```

*  rédémarrez votre recalbox


#### Vérifier l'adresse de l'I2C 
Vous devrez connaître l'adresse de votre I2C pour faire fonctionner certains scripts d'affichage.
En règle générale, l'adresse est 0x27 ou 0x3f

Lancez la commande suivante (celle-ci prend un certain temps pour se terminer), sur les très vieux modèles de raspberry la commande sera i2cdetect -y 0
```
Sur les raspberry récent (pi 3, pi2)
i2cdetect -y 1
```
<pre><code>
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- 27 -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --</code></pre>

l'adresse retourné par la commande dans le tableau nous indique :0x27

## Script d'affichage disponible pour recalbox.
https://forum.recalbox.com/topic/8689/script-clcd-display-on-recalbox

<img src="http://i.imgur.com/fsXfArEm.jpg">
<img src="http://i.imgur.com/qesmRu6m.jpg"