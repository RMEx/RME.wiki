> *Attention*, cette fonctionnalité n'est disponible que depuis `RME 2.1.0` et est encore en 
> phase d'incubation. N'hésitez pas à faire 
> [remonter des rapports de bugs](https://github.com/RMEx/RME/issues/new/choose) si vous découvrez 
> un problème à l'usage !

Quand on construit des systèmes évènementiels, on manipule très souvent des boucles. Même si les boucles RPGMaker permettent de faire énormément, elles sont tout de même très verbeuses. En effet, on ne dispose que de deux primitives pour construire des boucles : 

- `créer une boucle` ;
- `sortir de la boucle` (ou encore `Aller à l'étiquette`).

Dans beaucoup de cas, c'est parfaitement suffisant. Par exemple si je veux effectuer un système complexe en évènement, il est possible d'économiser les pages en respectant cette structure : 

![Un système classique](http://rmex.github.io/images/loop-1.png)

Même si c'est une approche commode de procéder, il arrive parfois que dès lors que l'on veuille travailler sur des boucles un peu plus spécifiques, par exemple, des boucles qui doivent maintenir un compteur, il faille écrire plus de code. On arrive souvent à des boucles très verbeuses/longues pour, au final, n'exécuter qu'une toute petite tâche. 

### Un premier scénario
Imaginons que nous voudrions faire compter un personnage jusqu'à un nombre décidé par le joueur. Voici comment il serait possible de procéder naïvement : 

![Un système de comptage](http://rmex.github.io/images/loop-2.png)

Concrètement, notre système est très proche du squelette présenté précédemment, on retrouve : 

- une phase d'initialisation ;
- la boucle de calcul ;
- après la boucle, la phase de conclusion.

Dans le cas des compteurs, il faut d'abord avoir **une variable** qui représente **l'objectif**, 
ensuite **une autre variable** qui représente **l'état courant** (on appelle souvent ça un *itérateur*). 
Ensuite, dans la boucle on défini une **condition de sortie** pour définir quand le système à fini de compter. Ensuite on a le corps du système, **l'action qui doit être répétée**. Et après notre boucle, 
la **phase de conclusion**.