Only for 3.2.11 and previous revision.

4 boutons on X Y B and A 

If you wish to change the button mapping in FBA you will have to edit this file:

`recalbox/scripts/generateEmuConfigs/createFBAConfig.sh`

Edit this part:

        fbabtn['a']='Y'
        fbabtn['b']='X'
        fbabtn['x']='B'
        fbabtn['y']='A'
        fbabtn['pageup']='L'
        fbabtn['pagedown']='R'
