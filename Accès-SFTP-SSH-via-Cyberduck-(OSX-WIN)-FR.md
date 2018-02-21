### Accès SFTP (SSH) avec Cyberduck OSX/WIN (FR)

Voici comment vous connecter sur Mac Osx et Windows en réseau à Recalbox en SFTP avec le logiciel Cyberduck.

Vous pourrez ainsi avoir accès, par exemple, au fichier `/boot/config.txt`
Attention sous WIN il faut utiliser uniquement "Notepad++" et pas le bloc-note (qui fera tout planter) pour éditer les fichiers, sous OSX "Textedit" fera parfaitement l'affaire.  

**Cyberduck** est un logiciel gratuit sur Mac et Windows de transfert de fichiers.
Il gère de nombreux protocoles : FTP, FTP-SSL, SFTP, WebDAV, Swift, S3, Google Cloud Storage, Windows Azure Storage, Dropbox, Google Drive, Backblaze B2 Cloud Storage, Backspace Cloud Files.

Commencez par télécharger Cyberduck à l’adresse suivante : https://cyberduck.io/

Ensuite il faut que votre Raspberry soit connecté à votre réseau local.

Comme nom de serveur vous pouvez utiliser "recalbox" ou l'adresse Ip de votre raspberry. Vous pouvez la trouver via le menu « options réseau », 
   
![text alternatif](http://i.imgur.com/j6JPi37.png.jpg)   
    

Chez moi l’ip est automatiquement réglée sur "192.168.1.16".  

Ensuite ouvrez Cyberduck et faîtes « ouvrir une connexion »
- Comme protocole au lieu de FTP mettez SFTP et dans le champ « port » mettez « 22 »
- Dans le champ « serveur » rentrez l’adresse ip de votre raspberry ou mettez "recalbox"
- nom d’utilisateur : root
- mot de passe : recalboxroot  
Cliquez ensuite sur le bouton « connecter » et autorisez les empreintes inconnues.   
 
![OSX](http://i.imgur.com/8u6bNOe.png)  
![WIN](http://i.imgur.com/cSd2vH7.png)  
  
Ensuite pour sauver la configuration dans un signet :   
    
![OSX](http://i.imgur.com/ePuP7Ez.png)   
![WIN](http://i.imgur.com/rqtvM9D.png)     

profitez-en pour le renommer avant de fermer la fenêtre :   

![OSX](http://i.imgur.com/WexZz6G.png) 
![WIN](http://i.imgur.com/pnIBXUL.png)   
Voilà, votre signet est sauvegardé.       
     
Le dossier config.txt se trouve dans `/boot/`
Le dossier partagé de recalbox dans `/recalbox/share/`
 __________________________________________________________

### **Mettre les droits en écriture sur la carte SD** 
Pour les utilisateurs expérimentés, vous pouvez passer les droits de la SD en écriture, permettant ainsi de modifier le fameux fichier `config.txt`.   
Dans Cyberduck dans le menu "aller" utilisez l’option envoyer une commande   
   
![OSX](http://i.imgur.com/1KWkCrH.png)  
![WIN](http://i.imgur.com/nNqzrhW.png)  

Et entrez :   

`mount -o remount,rw /boot`

Voilà, vous pouvez modifier le fichier `config.txt`, je vous conseille de faire une sauvegarde du fichier d’origine sur votre ordinateur avant de l'éditer avec Textedit sur Osx et Notepad++ sur Win (surtout pas wordpress, ça plantera tout le système).   
-> Au prochain redémarrage de la Recalbox les droits repasseront en lecture seule.
  
  
Source : https://forum.recalbox.com/topic/7341/tutoriel-se-connecter-en-ssh-pour-les-nuls-avec-cyberduck-pour-config-txt-osx-et-win