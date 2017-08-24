La Recalbox peut être controllé via n'importe quelle télécommande Infra rouge.

Cette fonctionnalité est pour Kodi..

Cela vous coutera environ 2€ et est très simple à mettre en place.The cost is about 2€ and it is quite simple to do.

**ATTENTION**: Nécéssite la version 4.0.0 de recalbox ou plus

# I - Prérequis
## A - Un récepteur Infrarouge
Pour fonctionner, vous allez avoir besoin d'un récepteur IR : comme un module 38KHz TSOP4838, noter que cela peut aussi fonctionner avec certain autre composant.
Vous pouvez en acheter sur internet pour environ 1€ chez n'importe quel revendeur d'électronique ou en ligne.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/tsop.jpg)

## B - Des cables dupont femelle/femelle.

Afin de raccorder facilement votre récepteur sans soudure, vous aurez besoin de 3 cables dupont F/F. Vous pouvez vous en procurer chez les mêmes revendeurs que votre récepteur pour quelques centimes.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/jumpers.jpg)

## C - Schema
Pour connecter le récepteurs et les cables, suivez le schéma suivant.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/schema.png)

Exemple de montage :

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/montage.jpg)

## D - Télécommande
Quasiment toutes les télécommandes sont supportés, à condition qu'elles utilisent des standards.

Personnelement, j'ai testé avec succès toutes mes télécommandes : 
- Une télécommande philips hifi.
- Une télécommande Samsung d'un enregistreur vidéo.
- Une télécommande universelle.
- Une télécommande d'un ordinateur MAC.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/remotes.jpg)

# II - Configuration
## A - config.txt
Ouvrez le fichier config.txt situé dans /boot/config.txt via ssh
Pensez à activer le mode lecture écriture sur la partition via la commande
'''
Mount -o remount, rw /boot
'''
Décommenter la ligne suivante en retirant le #
```
 #dtoverlay=lirc-rpi

devient

 dtoverlay=lirc-rpi
```
![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/config.png)

Redémarrer votre recalbox.
```
reboot
```

## B - Configuration télécommande
### 1. Vérification des évenements IR
Vérification que le matériel fonctionne.
Connectez vous à la recalbox via ssh ou directement sur le terminal (voir [[accès root sur Terminal  (FR)|accès root sur Terminal  (FR)]])
et lancez la commande suivante :
`lsmod`

Vous devez voir s'afficher une ligne commencant par lirc_rpi.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/lsmod.png)

Ensuite lancer la commande suivante :
`mode2 -d /dev/lirc0`

A chaque pression d'une touche de votre télécommande en face de votre récepteur, vous devriez voir apparaître des chiffres sur le terminal.
La télécommande et le récepteur fonctionne donc correctement.
Appuyez sur Ctrl+c pour quitterit.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/mode2.png)

### 2. Enregistrer votre télécommande

Lancez la commande : `irrecord -H default /tmp/custom.conf`

Appuyez sur entrée pour continuer.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord1.png)

Appuyez sur entrée pour continuer.

Maintenant presser les touches de votre télécomande aléatoirement jusqu'à afficher deux lignes de point sur l'écran
![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord2.png)


Définissez un nom pour votre télécommande.

![](http://i.imgur.com/ChPgJAx.png)

Presser les touches de votre télécommande aléatoirement jusqu'à afficher deux lignes de point sur l'écran

http://i.imgur.com/PN2lWXO.png

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord3.png)

Entrez le nom de votre touche parmi les noms ci-dessous et appuyez sur la touche de la télécommande :
- KEY_LEFT (Gauche)
- KEY_RIGHT (Droite)
- KEY_UP (Haut)
- KEY_DOWN (Bas)
- KEY_OK (ok)
- KEY_EXIT (retour/quitter)
- KEY_PLAY (Lecture et pause)
- KEY_STOP (stop)
- KEY_VOLUMEUP (volume +)
- KEY_VOLUMEDOWN (volume -)
- KEY_INFO (Affichage des infos à propos du media en cours de lecture)
- KEY_MUTE (Sourdine)
- KEY_POWER (quitter)
- KEY_MENU (menu)

Et éventuellement  :
- KEY_ENTER
- KEY_DELETE
- KEY_MEDIA
- KEY_RECORD
- KEY_PAUSE
- KEY_FASTFORWARD
- KEY_REWIND
- KEY_CHANNELUP
- KEY_CHANNELDOWN
- KEY_NEXT
- KEY_PREVIOUS
- KEY_EPG
- KEY_SUBTITLE
- KEY_LANGUAGE
- KEY_ZOOM
- KEY_VIDEO
- KEY_AUDIO
- KEY_NUMERIC_1
- KEY_NUMERIC_2
- KEY_NUMERIC_3
- KEY_NUMERIC_4
- KEY_NUMERIC_5
- KEY_NUMERIC_6
- KEY_NUMERIC_7
- KEY_NUMERIC_8
- KEY_NUMERIC_9
- KEY_NUMERIC_0
- KEY_RED
- KEY_GREEN
- KEY_YELLOW
- KEY_BLUE
- KEY_PVR
- KEY_RADIO

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord4.png)

Répetez l'opération pour l'ensemble ou un maximum de boutons sur votre télécommande.
Pour paramétrer de nouveau une touche, retaper son nom et recommencer.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord5.png)

Lorsque vous avez enregistré l'ensembles des touches voulues, appuyez sur entrée pour continuer puis appuyez sur une des touches très rapidement sans le **maintenir** et sans **changer de touches**.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irrecord6.png)

A la fin le programme est automatiquement fermé.

Si vous voulez recommencer, effacer le fichier de configuration via la commande : `rm /tmp/custom.conf` and redémarrer irrecord.

### 3. Fichier de configuration

Editez le fichier en lançant la commande : `nano /tmp/custom.conf`

Remplacer

 name  /tmp/custom.conf

par

 name  customremote

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/customremote.png)

Déplacer ensuite le fichier vers via `mv /tmp/custom.conf /recalbox/share/system/.config/lirc/lircd.conf`

Redémarrer votre recalbox ou relancer le service via la commande : `/etc/init.d/S25lircd restart`

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/keeprestart.png)

### 4. Check custom remote event
Type the command `irw`

Each time your press a button on the remote, you will see a line with the name of the button.

Press ctrl+c to quit.

![](https://raw.githubusercontent.com/wiki/recalbox/recalbox-os/images/ir/irw.png)

Now start Kodi and check it works ;-)

# III - Advanced configuration
## A - Lircmap.xml
You can customize the remote mapping by editing this file :

/recalbox/share/system/.kodi/userdata/Lircmap.xml

**Warning:** if you have removed manually the ~/.kodi directory and restart kodi without restarting the recalbox, you will not get the recalbox kodi customizations including the Lircmap.xml.

Consider copying /recalbox/share_init/system/.kodi/userdata/Lircmap.xml to /recalbox/share/system/.kodi/userdata/Lircmap.xml.

## B - remote.xml
You can edit the mapping between buttons and kodi action in this file :

/recalbox/share/system/.kodi/userdata/keymaps/remote.xml

## C - EXIT / STOP
About the fact that "Back" doesn't stop a film in Kodi :

If you don't like the default Kodi behavior or have only 1 button on your remote,

you can replace in the file remote.xml and in the section "&lt;FullscreenVideo&gt;", "&lt;back&gt;Back&lt;/back&gt;" by "&lt;back&gt;Stop&lt;/back&gt;"

## D - VOLUME UP/DOWN
This point is more for cec remote.

If your cec remote doesn't transfer the volume up/down, you can use some other key by replacing for example in the remote.xml in the global section :

      <skipplus>SkipNext</skipplus>
      <skipminus>SkipPrevious</skipminus>
by

      <skipplus>VolumeUp</skipplus>
      <skipminus>VolumeDown</skipminus>

## E - PAUSE on OK
I personnaly use the Refocus skin.
To make pause easier, mainly when using an Apple remote, you can :
modify the following file

~/.kodi/addons/skin.refocus/720p/VideoOSD.xml

by replacing

      <defaultcontrol always="true">700</defaultcontrol>

by

      <defaultcontrol always="true">705</defaultcontrol>
