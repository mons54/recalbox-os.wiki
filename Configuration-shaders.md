Voici comment ajouter un shader

Pour commencer il vous faut le logiciel [winscp](https://github.com/digitalLumberjack/recalbox-os/wiki/acces-via-WinSCP-%28FR%29) pour transférer fichiers et modifier d autres.


Télécharger le fichier scanline.glsl : https://app.box.com/s/10rjdgnc3a4uihxsnhal29rrekt5v17o
Puis le transférer vers un dossier <strong>shaders</strong> , le créer si il n existe pas

exemple : /recalbox/share/system/shaders
Attribuer les droits d'executions sur le dossier et le fichier
via winscp : faire un clic droit >propriétés > 0775

Editer le fichier `/recalbox/scripts/config/retroarch/retroarchcustom.cfg` 
Ajouter : 

`video_shader = "/recalbox/share/system/shaders/scanline.glsl"
video_shader_dir = "/recalbox/share/system/shaders/"
video_shader_enable = "true"`

Redémarrer votre recalbox.

Pour obtenir d autres **shaders** vous pouvez en télécharger sur cette page : https://github.com/gizmo98/common-shaders
il suffit de cliquer sur le bouton en bas à droite **download zip**