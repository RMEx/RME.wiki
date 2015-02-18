> **Attention, cette features n'est plus disponible (pour le moment) dans RME car elle introduisait des erreurs de sauvegarde**


Si je devais donner mon avis sur la plus grosse et la plus cool des nouveautés de RME, je pense que ce serait sans aucun doute celle-ci. Bien qu'elle soit l'issu d'une fusion entre tout ce que vous avez pu lire dans les pages précédentes (Déclencheurs personnalisés, commandes et sélecteurs), les micros évènements vous permettront d'économiser un nombre assez important d'évènements en processus parallèle, tout en gagnant en performance ! 

## Exécuter des portions d'évènements dans certains contextes
L'idée qui ressort d'un Micro-évènement est de permettre de n'exécuter des portions d'évènements que sous certaines conditions ! Par exemple, je voudrais que chaque fois que je clique sur un évènement, on affiche (au moyen de `p "lol"`) "lol" dans la console. Une solution serait de faire un évènement en processus parallèle avec une boucle etc. Et il faudrait répéter ce code si on voudrait ce comportement pour plusieurs évènements. Avouez que ce n'est pas très commode ? 

### La commande bind
Concrètement, la commande `bind` permet d'associer à des évènements (au moyen d'un sélecteur), une condition de déclenchement et une portion d'évènement à exécuter si la condition de déclenchement est respectée. Par exemple, pour reprendre l'exemple cité dans l'introduction, on utilisera cette commande : `bind(0, :click){|id| p "lol"}`. Une fois que cette commande sera exécutée, chaque fois que je cliquerai sur le héros, la console affichera le message "lol". 

#### Taxinomie de bind
Nous allons voir maintenant quelle est la forme de cette commande un peut particulière. Concrètement, là voici : 
`bind(SELECTEUR, TRIGGER){|id| CODE A EXECUTER}`. 

*    Le sélecteur n'a rien de complexe, vous pouvez vous référer à [cette section](https://github.com/funkywork/RME/wiki/Selecteurs-d'%C3%A9v%C3%A8nements)
*    Le déclencheur est la condition de déclenchement. Pour cet exemple nous utilisons un déclencheur pré-enregistré. Vous trouverez les déclencheurs pré-enregistré dans la section suivante. (Et nous verrons plus bas comment construire son propre déclencheur)
*    Le code a exécuter situés entre `{|id|` et `}`. Au sein de cette environnement, on peut utiliser la variable `id` pour récupérer l'identifiant de l'évènement qui a exécuté le déclencheur. Ce qui permet de n'exécuter la commande que dans le contexte du déclencheur. Vous pouvez mettre autant d'action que vous le désirez dans un Micro-évènement !

##### Liste des déclencheurs pré-enregistrés
Déclencheur|Description
--- | ---  
`:hover`|Vérifie que la souris se trouve sur un des événements référencés par le sélecteur.
`:press`|Vérifie que la souris clique en continu sur un des événements référencés par le sélecteur.
`:click`|Vérifie que la souris clique un des événements référencés par le sélecteur.
`:trigger`|Vérifie que la souris clique une fois sur un des événements référencés par le sélecteur.
`:release`|Vérifie que la souris est relâché sur un des événements référencés par le sélecteur.
`:repeat`|Vérifie que la souris clique de manière répétée sur un des événements référencés par le sélecteur.

##### Exemple d'utilisation
Par exemple, si nous désirerions connaitre le dernier évènement sur laquelle la souris à cliqué, il suffirait de créer un écouteur si tous les évènements : `bind(all_events, :click){|id| V[5] = id}`. Chaque fois qu'un évènement sera cliqué, la variable 5 prendra l'ID de l'évènement cliqué.

Un autre exemple (un peu étrange), serait : Chaque fois que je clique sur un évènement, je veux que l'image 1 reçoive un effet miroir : `bind(:all_events, :click){|id| picture_flip(1)}`.

#### Durée de vie 
Lorsqu'un Micro-évènement est lié, sa durée de vie est limité à la carte appelante. **Sauf pour l'évènement lié au héros, qui lui dure jusqu'à ce que l'on décide de l'interrompre. Cependant, il est possible de restreindre le nombre d'usage d'un Micro-évènement. Par exemple pour limiter le nombre d'appel de l'évènement précédent (celui qui applique un effet miroir à une image) à 3 usages, il suffirait de faire : `bind(:all_events, :click, 3){|id| picture_flip(1)}`. La forme d'un évènement à usage limité est donc : `bind(SELECTEUR, TRIGGER, LIMITE){|id| CODE A EXECUTER}`. La limite n'est pas générale mais liée par évènement. 

#### Limite d'usage
On ne peut lier qu'un seul Micro-évènement à un déclencheur pré-enregistré par évènement. Donc si on associe un Micro-évènement `:trigger` (par exemple) à un évènement qui en possède déjà un, ce dernier écrasera le déjà existant. Nous verrons, quand nous apprendrons à créer notre propre déclencheurs que cette limite peu très facilement être contournée.

### La commande unbind
Il est évident que la commande `unbind` permet de délier un Micro-évènement. En effet `unbind(SELECTOR)` déliera tous les Micro-évènements de tous les évènements pointés par le sélecteur. Cependant, il est possible de spécifier quel Micro-évènement délier en passant en second argument le nom du sélecteur à délier. Par exemple `unibind(selector, :press)` déliera de tous les évènements pointés par le sélecteur, le Micro-évènement `:press`.

### Construire vos propres déclencheurs
Il est évident que si les déclencheurs étaient limités à ceux pré-enregistrés, cette fonctionnalité serait fortement peu intéressante car il faudrait tout de même abuser des évènements en processus parallèle pour faire des choses plus complexes. C'est pour ça qu'il est possible de décrire son propre déclencheur. Pour ce faire, la forme de `bind` peut être comme ceci : `bind(SELECTEUR, NOM_DECLENCHEUR, trigger{|id| CONDITION}){|id| CODE A EXECUTER}`.

*    Le nom de déclencheur est obligatoire pour pouvoir supprimer l'évènement via la commande `unbind`. 
*    Le `trigger` est identique aux [déclencheurs personnalisés](https://github.com/funkywork/RME/wiki/D%C3%A9clencheurs-personnalis%C3%A9s), si ce n'est que la variable `id` permet de travailler sur l'évènement courant. 

#### Exemple d'utilisation
Imaginons que nous voudrions que chaque fois qu'un évènement, autre que le héros, se trouve sur la case 12x14, on affiche dans la console le message "l'évènement X est dans la case MAGIQUE". Je propose : 
`bind(all_events.not(0), :is_on_magic_square, trigger{|id| event_x(id) == 12 and event_y(id) == 14}){|id| p "l'évent #{id} est dans la case MAGIQUE"}`. 
Je reconnais que c'est un peu long, alors je propose une solution fragmentée : 
```ruby
no_heroes = all_events.not(0)
onsquare  = trigger{|id| event_x(id) == 12 and event_y(id) == 14}
bind(no_heroes, :is_on_magic_square, onsquare){|id|
   p "l'évent #{id} est dans la case MAGIQUE"
}
```

Comme pour les déclencheurs pré-enregistré, il est possible de restreindre leur durée de vie en ajoutant un nombre d'exécution. Par exemple : 
```ruby
no_heroes = all_events.not(0)
limit     = 10
onsquare  = trigger{|id| event_x(id) == 12 and event_y(id) == 14}
bind(no_heroes, :is_on_magic_square, onsquare, limit){|id|
   p "l'évent #{id} est dans la case MAGIQUE"
}
```
Pour limiter notre Micro-évènement à 10 usage par évènement sélectionné. 

## Conclusion
Même si l'usage des Micro-évènements peut paraître très complexe, je suis intimement convaincu qu'ils sont un véritable plus pour faciliter l'Event-Making, tout en proposant un véritable gain de performance (car ils sont plus légers à exécuter que des évènements en processus parallèles).  
Ils peuvent être déclarés dans les `map_onload` ou dans un évènement en processus parallèle qui se supprime après. Et peuvent réellement faire gagner beaucoup de temps.  
De mon point de vue, c'est la fonctionnalité la plus novatrice de RME.