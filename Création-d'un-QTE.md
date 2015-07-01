Les QuickTimeEvent, ou **QTE**, consistent à limiter le joueur dans ses actions. Par exemple, un QTE peut être une succession de touches à presser dans un bon ordre.

RME dispose d'une commande très simple pour faciliter la création de QTE :

##### [qte(key, time, *strict)](https://github.com/RMEx/RME/blob/master/doc/command_standard.md#qtekey-time-strict)

> Attend la saisie d'une touche pendant une durée donnée. La commande renvoie true si la touche a été saisie, false sinon.


> Nom|Type|Description
--- | --- | ---
`key`|`Symbol`|Touche qu'il faut presser avant la fin
`time`|`Fixnum`|Durée
`*strict`|`Boolean`|Difficulté, si elle vaut true, aucune erreur n'est admise, sinon les erreurs sont admises. Par défaut, `strict` vaut true;

Concrètement, lorsque cette commande est appelée, on attendra la saisie de la touche dans le temps imparti. Par exemple :

![QTEA](http://www.biloucorp.com/BCW/Nuki/RME/QTEA.png)

Lorsque l'événement sera déclenché, celui-ci sera bloqué en mode QTE pendant 60 secondes. Si avant les 60 frames, le joueur appuie sur une autre touche que la touche `:A` (par défaut : `shift`), l'évènement affichera "Vous avez perdu". Si le temps est écoulé avant que le joueur n'ait pu appuyer sur la touche `:A`, l'évènement affichera aussi "Vous avez perdu"; par contre, si le joueur appuie sur la bonne touche avant le temps imparti, l'évènement affichera "vous avez gagné".

Si l'attribut `strict` avait été mis à `false`, le joueur aurait eu le droit de faire des fautes durant le temps imparti. Cependant, je préfère les QTE où l'on n'a pas droit à l'erreur !

## Exemple avec affichage d'images
Voici un exemple de QTE avec affichage d'images :

![QTEA](http://www.biloucorp.com/BCW/Nuki/RME/QTEB.png)

Concrètement, on affiche une image (qui correspond ici à la touche fléchée sur laquelle le joueur devra appuyer). On la fait se déplacer (ici, il s'agit d'un zoom) pendant 20 frames, la durée du QTE (mais on peut bien évidemment spécifier une durée différente de celle du QTE). On définit ensuite la nature du QTE (comme vu précédement) dont on va vérifier la validité ou non pour effectuer des actions particulières. Enfin, on répète cette opération pour tous les éléments de la combinaison à vérifier. J'utilise des étiquettes pour ne dire qu'une fois si on a échoué ou non. (Ce QTE est très dur car je n'ai mis que 20 frames de délai !)

Il faudrait évidemment effacer l'image n°1, une fois le QTE fini.

## Génération de combinaison
Cette dernière manière est tout de même peu pratique ! En effet, imaginons que nous ayons 250 actions dans notre QTE ! Nous allons voir une autre commande très pratique :


##### random_combination(len, *keys)

> Renvoie une combinaison aléatoire (sous la forme d'un tableau itérable) de la taille spécifiée en argument, composée des paramètres des touches passées en arguments. (par exemple : random_combination(5, :UP, :DOWN, :LEFT, :RIGHT ) )


> Nom|Type|Description
--- | --- | ---
`len`|`Fixnum`|Nombre de combinaisons à générer
`*keys`|`Argslist`|Liste des touches pouvant constituer la combinaison

Il s'agit d'un tableau, [pour ceux qui ne s'en souviennent pas, on peut parcourir des tableaux dans RME](https://github.com/RMEx/RME/wiki/Retour-de-commandes#acc%C3%A9der-%C3%A0-un-%C3%A9l%C3%A9ment-dun-tableau). En pratique, il suffit de générer une combinaison, dans une variable par exemple, et de parcourir cette combinaison en affichant l'image correspondante. Démonstration :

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

Toutes les touches décrites [ici](https://github.com/RMEx/RME/blob/master/doc/Devices__Keyboard.md#deviceskeyboard) sont autorisées. Cependant, je conseille de n'utiliser que celles de RPGMaker (__i.e:__ `:A`, `:C`, `:B`, `:UP`, `:DOWN`, `:LEFT`, `:RIGHT`, `:X`, `:Y`, `:Z`, `:L`, `:R`) car ce sont des touches pouvant être paramétrées par l'utilisateur.
