[Retourner à l'index du Wiki](Home)

Dans ce tutoriel, nous allons voir étape par étape comment personnaliser le système de combat de base de RPG Maker VXAce, au moyen des évènements de combats, [les court-circuits](https://github.com/funkywork/RME/wiki/D%C3%A9clencheurs-en-combat). Nous avions vu dans la [section juste au dessus](https://github.com/funkywork/RME/wiki/jauges) comment créer une jauge, nous allons mettre en pratique ce que nous avons étudié dans l'ajout des jauges en combat.

## Première difficulté
Quand on programme un système en évènement relatif au système de combat, on ne connait généralement pas le nombre d'ennemi. Il faudra donc travailler avec des `offsets`. Qui seront des variables qui donneront le premier index. Pour "plus de lisibilité", j'utiliserai des [labels](https://github.com/funkywork/RME/wiki/Les-labels-et-les-labels-locaux). Par exemple, comme je ne sais pas à l'avance (et que ça change d'un combat à l'autre) le nombre de jauges à afficher, je décrirai un label pour le premier ID d'image de la jauge. 

De même que pour travailler sur chaque monstre individuellement, il me faudra ce qu'on appelle un itérateur, qui sera un simple compteur qui bouclera pour chaque monstre.

## Structure générale du projet 
Nous n'utiliserons qu'un seul évènement commun, nommé `BattleGauge` qui appellera plusieurs évènements communs que nous aurons créés. Le seul évènement qui sera `in_battle` sera `BattleGauge`.

### Image des jauges dont je me sers : 

![miniA](http://www.biloucorp.com/BCW/Nuki/RME/miniA.png)
![miniB](http://www.biloucorp.com/BCW/Nuki/RME/miniB.png)

La première étant pour le fond et la seconde pour le corps de la jauge. Le fond est appelé `miniA.png` et le corps `miniB.png`.

## Première étape : Initialiser les valeurs
La première étape de ce tutoriel sera de créer un évènement commun (que nous nommerons `[BattleGauge]Initialize` dont le rôle sera d'initialiser les labels que nous utiliserons. 

![Code](http://www.biloucorp.com/BCW/Nuki/RME/BJA.png)

Le code est volontairement commenté à foison, nous allons détailler le rôle des variables que nous définissons.

*  `L[:troop_id]` est assez simple, c'est juste une variable pour avoir rapidement accès à l'id du groupe que l'on combat. 
*  `L[:troop_size]` est le nombre d'ennemi que l'équipe doit combattre. 

Ces commandes sont trouvables dans la documentation, dans la section [En Combat](https://github.com/funkywork/RME/blob/master/doc/command_in_battle.md)

*  `L[:offset_bg]` et `L[:offset_fg]` donnent les indices minimums pour les fonds de jauges et pour les corps de jauges. Grâce à ces indices, on sait que les images de corps seront toujours au dessus des images de fond, car leurs id commencent après tous les fond affichable. En voyant l'itérateur, nous verrons comment se servir de ces variables pour fournir une image (enfin, ici, deux) par monstre.
*  `L[:last_hp]` est l'indice minimum des variables dans lesquels nous stockeront les points de vie des monstres. (Pour n'avoir à modifier la taille de la jauge que quand un monstre prend un dégat).

## L'itérateur
L'itérateur est un label un peu particulier, il s'agit d'une variable qui commence par valoir zéro, et qui s'incrémente à chaque passage dans la boucle. Comme les ennemis dans un groupe sont référencé par un numéro, le premier étant zéro, l'itérateur permet d'attribuer un passage de boucle par ennemi. Par exemple, pour avoir l'identifiant de l'image de fond de la jauge d'un ennemi, il suffit de faire `L[:offset_bg] + iterator`. Pour manipuler l'itérateur, je crées deux évènements communs. Le premier sert à l'initialiser à zéro et s'appelle `[BattleGauge]IteratorToZero`:

![Code](http://www.biloucorp.com/BCW/Nuki/RME/BJB.png)

Son rôle est simple, elle attribue zéro au label `L[:iterator]`. Si j'utilise un évènement commun, c'est parce que je m'en sers plusieurs fois. 

Le second évènement, nommé `[BattleGauge]IteratorIncr` s'occupera d'incrémenter l'itérateur : 

![Code](http://www.biloucorp.com/BCW/Nuki/RME/BJC.png)

Il se contente d'ajouter 1, et d'appliquer un modulo par la taille de l'équipe pour que la boucle ne dépasse jamais le nombre d'ennemi. Par exemple imaginons cet évènement : 

```ruby 
Evenement_commun("[BattleGauge]IteratorToZero")
Boucle 
  # Quelquechose
  Evenement_commun("[BattleGauge]IteratorIncr")
Fin_boucle
```

Le label `L[:iterator]` sera toujours compris entre zéro et le nombre d'ennemi (-1, car on commence à zéro). Cet itérateur nous permettra donc de faire des boucles qui ne se focaliserons que sur les ennemi, étape par étape.

## Afficher les jauges
L'enjeu de cette partie est assez important car elle va permettre de comprendre l'intérêt de l'itérateur. Ici nous allons devoir afficher toutes les jauges pleines au dessus des monstres.  Pour ça, il va falloir boucler sur tous les monstres du groupe que l'on combat dans un évènement commun `[BattleGauge]DisplayGauges`: 

![Code](http://www.biloucorp.com/BCW/Nuki/RME/BJD.png)

Cette partie n'est pas vraiment complexe (même si elle le parait). Concrètement, on calcul les positions des jauges. Comme vous pouvez le voir, on se sert d'une addition d'un offset avec l'itérateur pour récupérer le bon identifiant d'image. Il ya quelques ajustements pour positionner correctement les jauges. le `-33` est pour centrer la jauges au dessus de l'ennemi (la jauges fait 66pixels de large). L'usage de `max` permet de garantir que la jauge sera toujours visible, si un ennemi est trop grand et qu'elle doit sortir, elle sera affiché collé contre le haut de l'écran. 

On en profite aussi pour préparer les variables propres à chaque monstre qui stockent leurs points de vie. 

Comme l'itérateur est incrémenté via l'évènement commun, il faut lui demander explicitement de sortir de la boucle quand on a parcouru tous les monstres. Soit quand l'itérateur est égal à la taille du groupe - 1.

Donc on peut établir certains axiomes. Dans une boucle qui incrémente l'itérateur, partant de 0 :+1: 

*   `L[:offset_bg] + L[:iterator]` : ID du fond de la jauge pour le monstre parcouru
*   `L[:offset_fg] + L[:iterator]` : ID du corps de la jauge pour le monstre parcouru
*   `V[L[:last_hp] + L[:iterator]]` : Variable contenant les derniers points de vies stockés du monstre parcouru.

## Boucle générale