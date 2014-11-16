[Retourner à l'index du Wiki](Home)

Le principe des commandes est sans aucun doute une des plus grosses partie de ce document de référence. C'est grâce au commande que le makers peut s'affranchir de beaucoup de contraintes de RPG Maker.

## Qu'est ce qu'une commande
Typiquement, une commande n'est rien de plus qu'une action : 
*    Pouvant renvoyer une valeur (par exemple, les coordonnées d'un évènement)
*    Pouvant effectuer quelque chose (par exemple, effacer une image)
*    Pouvant effectuer quelque chose et renvoyer quelque chose

### Taxinomie d'une commande
Une commande est référencée par son nom. Elles sont généralement utilisées dans des appels de scripts. Mais peuvent être utilisée dans des scripts. Il existe plusieurs manière d'appeler une commande : 
*    `command(:nom_de_la_commande, arg1, arg2, arg3 etc.)`
*    `cmd(:nom_de_la_commande, arg1, arg2, arg3 etc.)`
*    `c(:nom_de_la_commande, arg1, arg2, arg3 etc.)`
*    `Command.nom_de_la_commande(arg1, arg2 etc.)`
*    `nom_de_la_commande(arg1, arg2 etc.)` : uniquement dans un appel de script.

Les premières formes permettent aux commandes d'être accessible de partout (si elles le permettent), la dernière n'est utilisable que dans les appels de scripts. Comme les commandes ont été pensées pour n'être utiles que dans des appels de scripts, dans la documentation, j'aurai l'habitude de n'utiliser que la dernière forme. 

### Usage de la documentation
Toutes les commandes sont référencée dans la documentation ([disponible ici](https://github.com/funkywork/RME/blob/master/doc/__command_list.md) ) et sont organisées par catégories. Chaque commande est décrite formellement. 

#### Arguments d'une commande
Une commande peut prendre plusieurs arguments (ou aucun). Si une commande ne prend aucun argument, il n'est pas nécessaire d'utiliser `()` en fin de commande. Par exemple la commande `mouse_x`, qui renvoie la position X de la souris n'en demande aucun, je peux donc tout à fait faire `V[1] = mouse_x` pour attribuer la position X de la souris au moment de l'appel à la variable 1.  
L'action d'attribuer une valeur à un argument est souvent nommée "passer x en argument".
Les arguments ont des types de données différents et ces types sont référencés dans la documentation. Voici les types que l'on peut trouver : 
*    `:Fixnum` : il s'agit d'un entier soit n'importe quel nombre entier de - l'infini à + l'infi. (1, 10, -7000 par exemple). **Il s'agit du type d'argument le plus fréquent**.
*    `:Float`: il s'agit de n'importe quel nombre à virgule
*    `:String`: il s'agit d'une chaine de caractères. Les chaines de caractères doivent toujours être placées entre guillemets ou entre apostrophe. (Par exemple `"chien"` est valide, mais `'chat'` aussi).
*    `:Boolean`: il s'agit de `true` (pour vrai, ou activé) ou `false` (pour faux ou désactivé). Une commande attendant un booléen peut donc prendre un interrupteur (local) à la place de `true` ou `false`
*    `:Symbol`: il s'agit d'un mot préfixé de `:`, par exemple `:chien` ou `:chat`. En général, quand une commande attend ce genre de paramètre, la liste des symboles autorisés est spécifiés dans la documentation.
*    `:Tone`: il s'agit d'une teinte, on conseillera d'utiliser la commande `tone(r, v, b, g)` qui génère une teinte pour la passer en argument.
*    `:Color`:il s'agit d'une couleur, on conseillera d'utiliser la commande `color(r, v, b, a)` qui génère une couleur pour la passer en argument.

##### Arguments par défaut
Lorsque dans la documentation, un argument est précédé de `*` c'est qu'il possède une valeur par défaut qu'il ne faut pas spécialement spécifier. Cependant, lorsqu'une commande possède plusieurs arguments par défaut, pour en spécifier un, il faut que tous les arguments "par défaut", situé à sa gauche soit spécifiés. Par exemple imaginons cette commande : `une_commande(a, b, c, *d, *e, *f)`, je peux l'utiliser de ces manières : 
*    `une_commande(truc, trac, troc)` et les arguments de d, e, f seront ceux par défaut
*    `une_commande(truc, trac, troc, tric)` et les arguments de e, f seront ceux par défaut
*    `une_commande(truc, trac, troc, tric, trec)` et l'argument f sera celui par défaut
*    `une_commande(truc, trac, troc, tric, trec, tryc)` et aucun argument par défaut ne sera utilisé.

Il est strictement impossible de jouir de l'argument e par défaut si on veut spécifier f. Cependant pas de panique, la documentation spécifie chaque fois la valeur de ces arguments par défaut.

##### Exemple de lecture de la documentation pour une commande
Prenons la commande `picture_show` comme exemple (parce qu'elle est longue !) et utilise plusieurs type d'arguments!

##### picture_show(id, name, *x, *y, *origin, *zoom_x, *zoom_y, *opacity, *blend_type)

> Affiche une image à l'écran

  
> Nom|Type|Description  
--- | --- | ---  
`id`|`Fixnum`|ID de l'image  
`name`|`String`|Nom de l'image (sans l'extension)  
`*x`|`Fixnum`|Position en X de l'image (par défaut 0)  
`*y`|`Fixnum`|Position en X de l'image (par défaut 0)  
`*origin`|`Fixnum`|Origine de l'image, 0 = Haut gauche, 1 = centré, [x,y] = orienté autours de X,Y, par défaut, zéro  
`*zoom_x`|`Fixnum`|Zoom sur la largeur de l'image par défaut 100 (pour 100%)  
`*zoom_y`|`Fixnum`|Zoom sur la hauteur de l'image par défaut 100 (pour 100%)  
`*opacity`|`Fixnum`|Opacité de l'image, par défaut 255 (de 0 à 255)  
`*blend_type`|`Fixnum`|Mode de fusion, par défaut 0, 0=Normal, 1=Addition, 2=Soustraction  