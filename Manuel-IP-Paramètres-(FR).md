Afin de sélectionner une adresse ip fixe pour votre recalbox, vous devrez modifier le fichier `/etc/network/interfaces`.

- [[Obtenez un accès root via Terminal | accès root sur-Terminal- (FR)]] et éditez le fichier avec : `nano /etc/network/interfaces`

Recherchez la ligne contenant l'interface que vous souhaitez modifier (ethX pour l'éthernet, wlanX pour le wifi) :
```
auto eth0
iface eth0 inet dhcp
```

Modifions l'adresse ip de eth0.
Remplacez les paramètres actuels par ceux de l'ip fixe :
```
auto eth0
iface eth0 inet static
        address 192.168.1.7
        netmask 255.255.255.0
        gateway 192.168.1.254
```

Rechargez les réglages avec : `ifdown eth0 && ifup eth0`