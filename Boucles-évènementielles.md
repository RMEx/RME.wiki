> *Attention*, cette fonctionnalité n'est disponible que depuis `RME 2.1.0` et est encore en 
> phase d'incubation. N'hésitez pas à faire 
> [remonter des rapports de bugs](https://github.com/RMEx/RME/issues/new/choose) si vous découvrez 
> un problème à l'usage !

Quand on construit des systèmes évènementiels, on manipule très souvent des boucles. Même si les boucles RPGMaker permettent de faire énormément, elles sont tout de même très verbeuses. En effet, on ne dispose que de deux primitives pour construire des boucles : 

- `créer une boucle` ;
- `sortir de la boucle` (ou encore `Aller à l'étiquette`).

Dans beaucoup de cas, c'est parfaitement suffisant. Par exemple si je veux effectuer un système complexe en évènement, il est possible d'économiser les pages en respectant cette structure : 

![Un système classique](https://rmex.github.io/images/loop-1.png)

Même si c'est une approche commode de procéder, il arrive parfois que dès lors que l'on veuille travailler sur des boucles un peu plus spécifiques, par exemple, des boucles qui doivent maintenir un compteur, il faille écrire plus de code. On arrive souvent à des boucles très verbeuses/longues pour, au final, n'exécuter qu'une toute petite tâche. 

### Un premier scénario
Imaginons que nous voudrions faire compter un personnage jusqu'à un nombre décidé par le joueur. Voici comment il serait possible de procéder naïvement : 

![Un système de comptage](https://rmex.github.io/images/loop-2.png)

Concrètement, notre système est très proche du squelette présenté précédemment, on retrouve : 

- une phase d'initialisation ;
- la boucle de calcul ;
- après la boucle, la phase de conclusion.

Dans le cas des compteurs, il faut d'abord avoir **une variable** qui représente **l'objectif**, 
ensuite **une autre variable** qui représente **l'état courant** (on appelle souvent ça un *itérateur*). 
Ensuite, dans la boucle on défini une **condition de sortie** pour définir quand le système à fini de compter. Ensuite on a le corps du système, **l'action qui doit être répétée**. Et après notre boucle, 
la **phase de conclusion**.

Tout ce code nécéssaire pour construire *un simple compteur* s'appelle, dans le jargon des programmeurs, du 
*boilerplate*. Quand on veut construire des systèmes ambitieux, ces petits détails récurents peuvent parfois
ralentir l'ambition. C'est pour cela que RME introduit des commandes pour enrichir les boucles !

### Un compteur implicite derrière chaque boucles

La première commande que nous allons observer est `loop_step`. Cette petite commande, qui ne prend pas
d'arguments *doit impérativement s'utiliser dans une boucle* (sinon elle renverra `nil`, ce qui 
correspond à "rien du tout"), et elle compte le nombre de fois que l'on traverse une boucle sans passer
par un `sortir de la boucle`. Elle nous permet donc de supprimer la variable `compteur` (et son
incrémentation) : 

![Un système de comptage avec loop_step](https://rmex.github.io/images/loop-3.png)

La logique d'incrémentation du compteur est encodé dans la fonction `loop_step`, il ne faut donc plus s'en
soucier ! Par contre, pour ceux qui essaient le code, vous remarquerez qu'au premier passage, `loop_step` vaut
`0`. C'est parce que la commande compte le nombre de fois que l'on a "traversé" la boucle. Pour avoir
exactement le même comportement que dans la version "pure event-making", il faudrait modifier l'attribution
de la variable de cette manière : `V[2] = loop_step + 1`. Mais c'est du détail !

> Il est bien sûr possible d'imbriquer des boucles, la commande restera cohérente (et si ce n'est pas le cas, 
> c'est un bug, et il en faut pas hésiter [à nous le communiquer](https://github.com/RMEx/RME/issues/new/choose)
> pour que nous puissions le corriger !

Bon, c'est "un peu plus court", mais je dois toujours gérer la logique "de sortie de la boucle". Heureusement, RME offre **des décorateurs aux boucles pour construire des boucles plus expressives**. 


### Une boucle qui implémente un compteur

Essayons de raccourcir notre système en utilisant la commande `loop_times`. Cette commande est un **décorateur**
**de boucles**. Il doit **impérativement** être utilisé juste avant une boucle, et il va "modifier" le
comportement de la boucle. Ici, la commande `loop_times(N)` va permettre de dire à la boucle : 

> J'aimerais que tu t'exécutes N fois avant de sortir

De ce fait, plus besoin d'écrire nos conditions de sorties. Essayons de voir ce que cela donne : 

![Un système de comptage avec loop_times et loop_step](https://rmex.github.io/images/loop-4.png)

Cette fois-ci, on n'a plus du tout de conditions dans notre boucle. Par contre, rien ne vous empêche de tout
de même sortir de la boucle. Sachez juste que quand vous "reviendrez" dans la boucle, elle repartira de zéro.