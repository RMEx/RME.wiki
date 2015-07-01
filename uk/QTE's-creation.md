
Quick Time Events, or **QTE**, are a way to limit players' actions. Usually, a QTE consists in a series of keys that the user has to press in the correct order.

RME provides a handy command to make QTE's creation easier:

##### [qte(key, time, *strict)](https://github.com/RMEx/RME/blob/master/doc/command_standard.md#qtekey-time-strict)

> Waits the trigger of a key, during a certain period of time. The command returns true if the correct key has been triggered, false otherwise.


> Name|Type|Description
--- | --- | ---
`key`|`Symbol`|Key that the player has to press before the period's end
`time`|`Fixnum`|Period
`*strict`|`Boolean`|Hardness, if this equals true, no mistake accepted, otherwise mistakes are allowed. By default this equals true.


Concretely, when this command is called, we wait the key's triggering until the alloted time ends. For instance:

![QTEA](http://www.biloucorp.com/BCW/Nuki/RME/QTEA.png)

When the event starts, we will wait 60 frames. During these 60 frames, if the player presses a key which is not `:A` (by default, this key is set as : `:shift`), the event will display "Vous avez perdu". This same message will be displayed if the player has not pressed any key during these 60 frames. On the other side, if the key `:A` is indeed pressed before time runs out, the event will display "Vous avez gagné".

If the `strict` attribute has been set to `false`, the player will have the opportunity to make several mistakes during the elapsed time. However, we prefer QTE where no mistakes are admitted !

## Exemple avec affichage d'image
Voici un exemple de QTE avec affichage d'image :

![QTEA](http://www.biloucorp.com/BCW/Nuki/RME/QTEB.png)

Concrètement, on affiche une image (qui correspond au caractère à afficher, moi ici, je n'utilise que des flèches). On le fait se déplacer (je fais un zoom) de la durée du QTE, et ensuite on vérifie le QTE, et on répète cette opération pour tous les éléments de la combinaison à vérifier. J'utilise des étiquettes pour ne dire qu'une fois si on a échoué ou non. (Ce QTE est très dur car je n'ai mis que 20 frames de délai !)

Il faudrait évidemment effacer l'image 1 une fois que le QTE est fini.

## Génération de combinaison
Cette dernière manière est tout de même peu pratique ! En effet, imaginons que nous ayons 250 actions dans notre QTE ! Nous allons voir une autre commande très pratique :


##### random_combination(len, *keys)

> Renvoie une combinaison (tableau itérable) aléatoire de la taille spécifiée en argument, composée des paramètres des touches passées en arguments. (par exemple : random_combination(5, :UP, :DOWN, :LEFT, :RIGHT ) )


> Nom|Type|Description
--- | --- | ---
`len`|`Fixnum`|Args description
`*keys`|`Argslist`|Liste des touches pouvant constituer la combinaison

Il s'agit d'un tableau, [pour ceux qui ne s'en souviennent pas, on peut parcourir des tableaux dans RME](https://github.com/RMEx/RME/wiki/Commands-feedback#acc%C3%A9der-%C3%A0-un-%C3%A9l%C3%A9ment-dun-tableau). Concrètement, il suffit de générer une combinaison, dans une variable par exemple, et de parcourir cette combinaison en affichant l'image correspondante. Démonstration :

![QTEA](http://www.biloucorp.com/BCW/Nuki/RME/QTEC.png)

Concrètement, on génère une combinaison aléatoire que l'on parcourt. Ce qui permet de générer rapidement des QTE à taille variable !

## QTE Infini
Faire un QTE infini fonctionne presque exactement de la même manière, sauf qu'il ne faut pas se soucier de l'itérateur. Pour ça on se sert de la commande :

##### pick_random(*elts)

> Renvoie un élément au hasard du tableau (ou de la liste d'argument)


> Nom|Type|Description
--- | --- | ---
`*elts`|`ArgsList`|éléments dans lesquels piocher un élément aléatoire. Soit pick_random(a, b, c, d...etc.) soit pick_random([a,b,c,d...etc])

Par exemple :

![QTEA](http://www.biloucorp.com/BCW/Nuki/RME/QTED.png)

On génère l'élément de la combinaison à chaque passage dans la boucle.

## Rendu en GIF

Voici un petit rendu (trop lourd) des deux derniers exercices :

![QTEA](http://www.biloucorp.com/BCW/Nuki/RME/QTEE.gif)

## Touches autorisées

Toutes les touches décrites [ici](https://github.com/RMEx/RME/blob/master/doc/Devices__Keyboard.md#deviceskeyboard) sont autorisées. Cependant, je conseille de n'utiliser que celles de RPGMaker (c'est à dire :A, :C, :B, :UP, :DOWN, :LEFT, :RIGHT, :X, :Y, :Z, :L, :R ) car ce sont des touches pouvant être paramétrées par l'utilisateur.
