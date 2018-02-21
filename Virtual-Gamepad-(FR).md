[Le projet de Miroof - Virtual Gamepads](https://github.com/miroof/node-virtual-gamepads) apporte une nouvelle fonctionnalité à recalbox : jouer aux jeux avec votre smartphone comme manette !  

Vous pouvez ajouter jusqu'à 4 manettes à la fois.  

Quand vous connectez votre recalbox au réseau, vous n'avez qu'à obtenir votre adresse ip locale dans les **OPTIONS RESEAU**. Puis à connecter votre smartphone sur le même réseau wifi que votre recalbox, ouvrir votre navigateur web et taper :
```
http://[ip de la recalbox]:8080
```
Exemple : 
```
http://192.168.1.30:8080
```

Une nouvelle manette est alors ajoutée dans recalbox. Vous pouvez alors soit démarrer un jeu ou aller dans les réglages manettes pour affecter cette nouvelle manette à un joueur.

![virtual gamepad](https://github.com/miroof/node-virtual-gamepads/raw/resources/screenshots/standalone.png?raw=true)


Plus d'informations sur le fonctionnalités : [https://github.com/miroof/node-virtual-gamepads#features](https://github.com/miroof/node-virtual-gamepads#features)