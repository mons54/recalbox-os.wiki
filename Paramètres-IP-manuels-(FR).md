### Recalbox 4.0

Afin de sélectionner une adresse ip fixe pour votre recalbox, vous devrez modifier le fichier `/etc/network/interfaces`.

- [[Obtenez un accès root via Terminal | accès root sur-Terminal- (FR)]] et éditez le fichier avec : `nano /etc/network/interfaces`

Pour une solution permanente vous devez modifier le fichier interfaces.base . Et avant de le modifier, vouis devez monter le ssytème de fichiers en lecture écriture. Essayez les commandes: 
mount -o remount,rw / 
nano /etc/network/interfaces.base

- [Partition en écriture pour Recalbox 4.0.0](https://github.com/recalbox/recalbox-os/wiki/partition-en-ecriture-%28FR%29)   
    

Recherchez la ligne contenant l'interface que vous souhaitez modifier (ethX pour l'éthernet, wlanX pour le wifi) :
```
auto eth0
iface eth0 inet dhcp
```

Modifions l'adresse ip de eth0.     
- Remplacez les paramètres actuels par ceux de l'ip fixe : 
```
auto eth0
iface eth0 inet static
     address 192.168.1.10
     network 192.168.1.0
     netmask 255.255.255.0
     broadcast 192.168.1.255
     gateway 192.168.1.254
```
(dans cet exemple votre réseau local derrière votre box est 192.168.1.x . L’adresse de votre box est 192.168.1.254. Le masque de votre réseau est donc 255.255.255.0. Et vous souhaitez que votre adresse soit 192.168.1.10)

- Rechargez les réglages avec : `ifdown eth0 && ifup eth0`

### A partir de Recalbox 4.1

- [[Obtenez un accès root via Terminal | accès root sur-Terminal- (FR)]]

- Tapez `connmanctl services` et notez ce que vous obtenez, par exemple: `*AO Wired ethernet_b827eb6462be_cable`

- Tapez ensuite:
`cd`

`export TERM=xterm`

`nano custom.sh`

```
#!/bin/bash
/usr/bin/connmanctl config ethernet_b827eb6462be_cable --ipv4 manual 192.168.1.181 255.255.255.0 192.168.1.1
```
Remplacez ethernet*** par la valeur obtenue précédemment et l'adresse IP par celle que vous voulez donner.
Ensuite `Ctrl X` puis `Y` puis `Entrée`
Enfin tapez `chmod +x custom.sh` puis `reboot` pour redémarrer votre Recalbox.