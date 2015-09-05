Il existe différentes version de manettes PS3 _sixaxis_ et _dualshock3_ sur le marché.

Recalbox supporte les par défaut les manettes officielles. Mais si vous possédez un clone GASIA ou Shanwan vous devez modifier le pilote dans [[recalbox.conf|recalbox.conf-(FR)]] en modifiant la ligne :

`controllers.ps3.driver=official`

| Modèle | Pilote  |
| :------------ | :------------------- | 
| Sixaxis       | `official`           |
| Dualshock3    | `official`           |
| US Sixaxis    | `shanwan` :question: |
| Shanwan       | `shanwan`            |
| Gasia         | `gasia`              |
