### Connexion réseau SSH avec Cyberduck

Voici comment vous connecter sur Mac Osx et Windows en réseau à Recalbox avec le logiciel Cyberduck.

Vous pourrez ainsi avoir accès facilement au fichier `/boot/config.txt` sur lequel se porte notre exemple.  

Si vous êtes un habitué des outils du shell, passez votre chemin ce wiki concerne l'utilisateur moyen Windows ou  plus particulièrement Mac (vu que Winscp n'existe pas sur Osx). Malgré que les captures d'écran aient été faites sur mac, le tutoriel est aussi valable pour les utilisateurs windows étant donné les différences minimes entres les deux versions du logiciel.

**Cyberduck** est un logiciel gratuit sur Mac et Windows de transfert de fichiers.
Il gère de nombreux protocoles : FTP, FTP-SSL, SFTP, WebDAV, Swift, S3, Google Cloud Storage, Windows Azure Storage, Dropbox, Google Drive, Backblaze B2 Cloud Storage, Backspace Cloud Files.

Pour commencer, téléchargez Cyberduck à l’adresse suivante : https://cyberduck.io/

Ensuite il faut que votre Raspberry soit connecté à votre réseau local.

Vous pouvez trouver l’adresse ip de votre raspberry via le menu « options réseau »   
   
![text alternatif](http://i.imgur.com/j6JPi37.png.jpg)   
    

Chez moi l’ip est automatiquement réglée sur "192.168.1.16"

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
Pour les bidouilleurs avertis, vous pouvez passer les droits de la SD en écriture, permettant ainsi de modifier le fameux fichier `config.txt`.   
Dans Cyberduck dans le menu "aller" utilisez l’option envoyer une commande   
   
![text alternatif](http://i.imgur.com/1KWkCrH.png)

Et entrez :   

`mount -o remount,rw /boot`

Voilà, vous pouvez modifier le fichier `config.txt`, je vous conseille de faire une sauvegarde du fichier d’origine sur votre ordinateur.   
-> Au prochain redémarrage de la Recalbox les droits repasseront en lecture seule.
  
  
Source : https://forum.recalbox.com/topic/7341/tutoriel-se-connecter-en-ssh-pour-les-nuls-avec-cyberduck-pour-config-txt-osx-et-win