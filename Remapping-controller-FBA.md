4 boutons on X Y B et A 

Si vous souhaitez changer le mapping des boutons pour FBA il faut éditer ce fichier 

`recalbox/scripts/generateEmuConfigs/createFBAConfig.sh`

Modifier cette partie:  

declare -A fbabtn

        fbabtn['a']='Y'

        fbabtn['b']='X'

        fbabtn['x']='B'

        fbabtn['y']='A'

        fbabtn['pageup']='L'

        fbabtn['pagedown']='R'
