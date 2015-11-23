Mupen64plus n'est pas configuré automatiquement par recalbox comme c'est le cas pour les autres émulateurs. Vous devez donc le faire manuellement.

Le mode vidéo utilisé pour la N64 est configuré dans le fichier [recalbox.conf](https://github.com/recalbox/recalbox-os/wiki/recalbox.conf-%28FR%29). 

Par défaut le mode utilisé est `n64.videomode=DMT 9 HDMI` correspondant à une résolution en **800x600**. Il s'agit de la **résolution maximale** utilisable par un Raspberry Pi 2 car une résolution supérieure ne permet pas d'assurer une fluidité suffisante.

Cependant tous les écrans (TV, moniteur...) ne possèdent pas la même compatibilité envers les modes vidéos. Si vous lancez un jeux N64 et que vous avez un écran noir avant de retourner sous Emulationstation c'est que votre mode vidéo actuel n'est pas compatible avec votre écran. Dans ce cas vous devez déterminer les modes vidéos comptatibles pour votre écran.
