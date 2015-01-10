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

### Base de données statique

