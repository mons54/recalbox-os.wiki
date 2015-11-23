Si vous voulez utiliser un Raspberry Pi avec recalbox pour créer un "**Bartop**" ou une **borne d'arcade**, vous pouvez facilement configurer recalbox pour répondre à votre besoin.

# A - GPIO
Vous pouvez configurer le pilote GPIO de la recalbox dans le fichier [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28FR%29). Ce pilote crée deux joysticks sur le système et directement contrôlés par les PINS GPIO du Raspberry Pi.

Pour cela vous n'avez pas besoin d'un hub USB car vous connecterez vos boutons directement sur les [GPIO](https://github.com/recalbox/recalbox-os/wiki/GPIO-controllers-%28FR%29).

# Configuration vidéo
Beaucoup de "bartops" utilisent un vieil écran LCD ou des écrans de télévision CRT utilisant une des connexions suivante : 
* Ecran VGA : vous aurez besoin d'un convertisseur HDMI / VGA (convertisseur actif) coûtant dans les 10€. Si vous êtes sur un écran 4/3 vous aurez besoin de changer le mode vidéo pour le passer à `global.videomode=default` pour tout vos émulateurs dans le fichier [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28FR%29).
* Ecran DVI : vous aurez besoin d'un adaptateur HDMI / DVI (convertisseur passif). Vous aurez probablement besoin de modifier votre fichier [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28FR%29) en vous basant basant sur le [Mini HowTo - Connectez votre recalbox à un écran DVI].
* Ecran CRT : Vous aurez besoin d'un 