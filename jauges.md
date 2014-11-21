[Retourner à l'index du Wiki](Home)

> Avant toute chose, je m'excuse d'avance du peu d'originalité de ce premier tutoriel (honteusement plagié de l'Event Extender). Cependant, pour ceux ne connaissant pas le tutoriel original et aussi dans l'objectif de le réécrire en plus complet, j'ai pensé qu'évoquer l'usage des images dans RME était une bonne chose !

## Créer des jauges
Il existe plusieurs manières de créer des Jauges. Sur cette page nous n'évoquerons qu'une seule des manière. Celle qui consiste à changer la largeur (ou la hauteur pour une jauge verticale) d'une image.  
En *EventMaking* classique, c'est souvent très loooong car on ne peut pas modifier le zoom d'une image en fonction de variables. Donc en général, il faut faire cent conditions (une par pourcentage). RME rajoute des commandes pour modifier le `zoom_x` (horizontal) et le `zoom_y`. Comme ces commandes sont des appels de scripts, on peut leur donner en argument des variables (locales ou non) sans aucun soucis. 

### Images utilisées 
Pour représenter une jauge, nous allons nous servir de deux images : 
![jauge_content](http://www.biloucorp.com/BCW/Nuki/RME/jaugeA.png) et ![jauge_bg](http://www.biloucorp.com/BCW/Nuki/RME/jaugeB.png)  
Une fois superposées, ces deux images donnent une image comme ceci :   
![jauge_content](http://www.biloucorp.com/BCW/Nuki/RME/jaugeFull.png)  
Les deux images ont la même tailles. La première correspond au contenu de la jauge. C'est elle qui se rétrécira en fonction des points de vies. La seconde est le fond et elle gardera toujours la même taille.

### Un processus parallèle 
Comme beaucoup de systèmes, tout commence avec un évènement en processus parallèle. Voyons sa forme : 
```
Afficher le fond sur l'image 1
Afficher le contenu sur l'image 2 
Boucle 
   attendre 1 frame 
   calculer le pourcentage de vie 
   modifier le zoom_x de l'image en fonction du pourcentage de vie
fin boucle 
```
 C'est très simple. Au début de l'évènement en processus parallèle, on initialise les image. Ensuite vient une boucle (qui s'exécute plus vite encore qu'un évènement en processus parallèle) dans lequel le `attendre 1` évite simplement les lags. La boucle permet aussi de ne jamais ré-afficher les images, une autre solution aurait été d'afficher les images sur une première page, ensuite d'activer l'interrupteur local A, et sur la seconde page, elle aussi en processus parallèle, calculer le pourcentage et modifier le `zoom_x`. Cependant, j'ai l'habitude de choisir la boucle, surtout pour de si petits évènements.

#### Calculer le pourcentage de point de vie
Avant de calculer le pourcentage, il faut savoir de quelles valeurs on va parler. Dans notre cas, notre jauge affichera les points de vies du héros n°1. Pour ça il nous faut ses points de vies, accessibles via la commande `actor_hp(ID)` et ses points de vies maximum, accessibles via la commande `actor_hp_max(ID)`.

Le calcul de pourcentage peut se faire manuellement : `(actor_hp(1) / actor_hp_max(1)) * 100`. Cependant, RME possède une commande pour directement produire un pourcentage. La commande `percent(valeur, max)`. Dans notre cas, le pourcentage de point de vie s'obtient donc comme ceci : `percent(actor_hp(1), actor_hp_max(1))`. 

> J'aurais pu créer des variables pour `actor_hp` et `actor_hp_max`, mais ici je pense que ce n'est pas nécessaire car le code est assez claire.

Nous pouvons récapituler notre évènement : 

![Code évènementiel](http://www.biloucorp.com/BCW/Nuki/RME/codeJaugeA.png)

Ou alors en utilisant "plus" de commandes évènementiels et en ne passant pas par une variable temporaire pour stocker le pourcentage : 
![Code évènementiel](http://www.biloucorp.com/BCW/Nuki/RME/codeJaugeB.png)

Personnellement, voici le résultat que j'obtiens avec ce code : 

![Rendu](http://www.biloucorp.com/BCW/Nuki/RME/renderJauge.gif)