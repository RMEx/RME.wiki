## Une syntaxe plus légère
Les variables et les interrupteurs sont très utilisés dans la création de jeu RPG Maker. En général, les fenêtres du logiciel permettent d'affecter des variables à certaines valeurs (par exemple la position x et y d'une image ou encore les coordonnées de téléportation du héros), cependant, leur utilisation dans un appel de script est long. Pour appeler une variable et un interrupteur, la syntaxe est comme ceci :

*   `$game_variables[id désiré]` pour accéder à une variable
*   `$game_switches[id désiré]` pour accéder à un interrupteur

Le premier objectif de ce script aura été de simplifier l'accès aux variables et aux interrupteurs. Maintenant il suffit d'utiliser les lettres `V` (pour les variables) et `S` (pour les interrupteurs).  
Leur syntaxe est donc comme ceci :

*   `V[id désiré]` pour accéder à une variable
*   `S[id désiré]` pour accéder à un interrupteur

## Les variables

L'attribution de valeur à une variable devient donc très facile. Par exemple, pour donner la valeur 134 à la variable 98, il suffira de faire, dans un appel de script (ou dans un script complet) :
`V[98] = 134`  
Étant donné qu'il est possible d'utiliser cette syntaxe partout, il serait tout à fait envisageable de faire :
`V[V[12]] = V[1]+V[2]*V[3]`  
Ce qui correspond à dire que la valeur de la variable 12 sera l'ID de la variable que l'on modifie, et qu'on lui donnera la valeur de la variable 1 plus le produit de la variable 2 et de la variable 3.
Il existe une série d'opérateur en plus de `+` et `*`, voici une liste rapide (et potentiellement non exhaustive) des opérateurs possibles :

### Opérations arithmétiques

*    `+` Addition
*    `-` Soustraction
*    `*` Multiplication
*    `/` Division entière (5/2 = 2)
*    `**` Puissance (3 ** 2 = 9)
*    `%` Modulo, le reste de la division entière 