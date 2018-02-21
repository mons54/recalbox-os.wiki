### Connexion réseau SSH avec Cyberduck

Voici comment vous connecter sur Mac Osx via le réseau à Recalbox avec le logiciel Cyberduck.

Vous pourrez ainsi avoir accès facilement aux différents fichiers de configuration comme par exemple `/boot/config.txt`.  

Si vous êtes un habitué des outils du shell, ce tutoriel n'est pas fait pour vous , il s'adresse aux utilisateurs de MacOS qui ont besoin d'une interface graphique.   

**Cyberduck** est un logiciel gratuit sur Mac et Windows de transfert de fichiers.
Il gère de nombreux protocoles : FTP, FTP-SSL, SFTP, WebDAV, Swift, S3, Google Cloud Storage, Windows Azure Storage, Dropbox, Google Drive, Backblaze B2 Cloud Storage, Backspace Cloud Files.

Pour commencer, téléchargez Cyberduck à l’adresse suivante : https://cyberduck.io/

Ensuite il faut que votre Raspberry soit connecté à votre réseau local.

Vous pouvez trouver l’adresse ip de votre raspberry via le menu « options réseau »   
   
![text alternatif](http://i.imgur.com/j6JPi37.png.jpg)   
    

Ensuite ouvrez Cyberduck et faîtes « ouvrir une connexion »
- Comme protocole au lieu de FTP mettez SFTP et dans le champ « port » mettez « 22 »
- Dans le champ « serveur » rentrez l’adresse ip de votre raspberry
- nom d’utilisateur : root
- mot de passe : recalboxroot
Cliquez ensuite sur le bouton « connecter ».   
 
![text alternatif](http://i.imgur.com/8u6bNOe.png)

Ensuite pour sauver la configuration dans un signet :   
    
![text alternatif](http://i.imgur.com/ePuP7Ez.png)   
   
profitez-en pour le renommer avant de fermer la fenêtre :   

![text alternatif](http://i.imgur.com/WexZz6G.png)   
   
Voilà :    
![text alternatif](http://i.imgur.com/kvgMoPt.png)   
   
Le dossier config.txt se trouve dans `/boot/`
Le dossier partagé de recalbox dans `/recalbox/share/`
 __________________________________________________________

### **Mettre les droits en écriture sur la carte SD** 
Vous devez passer les droits de la SD en écriture, pour modifier le fameux fichier `config.txt`.   
Dans Cyberduck dans le menu "aller" utilisez l’option envoyer une commande   
   
![text alternatif](http://i.imgur.com/1KWkCrH.png)

Et entrer :   

`mount -o remount,rw /boot`

Voilà, vous pouvez modifier le fichier `config.txt`, je vous conseille de faire une sauvegarde du fichier d’origine sur votre ordinateur.   
-> Au prochain redémarrage de la Recalbox les droits repasseront en lecture seule.
  
  
Source : https://forum.recalbox.com/topic/7341/tutoriel-se-connecter-en-ssh-pour-les-nuls-avec-cyberduck-pour-config-txt-osx-et-win