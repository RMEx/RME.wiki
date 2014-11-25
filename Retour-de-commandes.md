[Retourner à l'index du Wiki](Home)
Une commande peut être une `Action`, par exemple `picture_show`, qui se contente d'afficher une image, mais peut aussi renvoyer une information. Par exemple `mouse_x`, qui renverra la position `x` de la souris.

## Une commande peut être liable
Il existe plusieurs types de retour de commande. La plupart des commandes renvoyant des informations, les renvoies sous forme d'entier. Elles peuvent donc être liées à une variable. Par exemple : `V[1] = mouse_x`. Les commandes renvoyant `true` ou `false` peuvent être associés à un des interrupteurs. (`true` correspondant à l'interrupteur activé, `false` à l'interrupteur désactivé).  
Ils peuvent aussi être directement lié à une condition. Par exemple : `Si Script : mouse_x > 15` ou encore `Si Script : actor_has_weapon?(1)`.  
Par convention, une commande renvoyant `true` ou `false` termine par un point d'interrogation. 

### Commandes renvoyant des tableaux