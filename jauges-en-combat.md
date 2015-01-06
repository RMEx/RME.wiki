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

