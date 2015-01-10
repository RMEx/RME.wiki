[Retourner à l'index du Wiki](Home)

Une des chose les plus "limité" de RPGMaker est la base de données. En effet, on ne peut pas créer de nouveaux champs ni de nouvelles tables. On ne peut qu'ajouter des enregistrements dans les structures déjà prévues. Dans l'idéologie générale de RME, nous avons implémenté un système de base de données extensible à souhait.

## Un peu de terminologie
Pour être sur la même longueur d'onde, voici un résumé du vocabulaire que l'on utilisera dans cette section.

*   Une **table** est une structure de données dotée de caractéristique
*   Un **champ** est une caractéristique de tables
*   Un **enregistrement** est une entrée dans la base de données
*   Une **clé primaire** est un champ qui sert à l'indexation des enregistrements
*   Un type est un domaine de restriction d'une table (mais c'est plus optionnel de le savoir;)) 

Par exemple, dans la base de données de RPGMaker, voici un exemple de à quoi correspondent ces mots : 

![bddRM](http://biloucorp.com/BCW/Nuki/RME/db.png)

Et comme vous pouvez le voir, alors que l'on peut ajouter autant d'enregistrement que l'on veut, on ne peut pas altérer la structure d'une table. 

## Deux types de base de données ajoutées 
Deux bases de données ont étés ajoutées à RME, la première est un complément de la base de données native, elle permet de décrire des données statiques, qui ne changeront pas en cours de jeu. Et une base de données dynamique, qui elle est vide au lancement du jeu et est remplie en cours de jeu (et sauvegardée lors des sauvegarde). Typiquement, la base de données statique permet de décrire des nouvelles structures de données et la base de données dynamique des inventaires. La procédure de création de table est presque identique pour les deux bases de données.

### Des champs typés
Les champs de la base de données sont typés. Ce qui veut dire qu'à l'exécution du jeu, la base de données vérifie leur validité (dans la mesure du possible). Par contre, il est nécessaire d'exprimer ces champs. 

### Création d'une table
En règle général, la création d'une table se fait dans l'éditeur de script. J'ai pris l'habitude de réserver un champs de script libre en dessous des composants de RME dans lequel j'écrit toutes mes tables. La description d'une table est de cette sorte : 

```ruby
class NomDeLaTable < TypeDeLaTable
  pk type :champ_cle_primaire 
  type :un_autre_champ
  type :encore_un_autre_champ
end
```
La ligne `type :quelqchose`, type est à remplacer par le type désiré. Par exemple, pour représenter la description d'une quête dans la base de données statique on pourrait proposer ce schéma : 

```ruby
class Quest < Static::Table
    pk integer :id 
    string :name
    string :description
    integer :gold
    integer :exp
end
```

Et pour sa version dynamique : 

```ruby
class Game_Quest < Dynamic::Table
    pk integer :quest_id
    boolean :finished
end
```
Où la clé primaire serait l'id de la Quête représenté statiquement.
Chaque champ doit impérativement être typé pour qu'a chaque insertion, il y ait une conversion dans le bon type (si possible).
