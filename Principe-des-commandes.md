[Retourner à l'index du Wiki](Home)

Le principe des commandes est sans aucun doute une des plus grosses partie de ce document de référence. C'est grâce au commande que le makers peut s'affranchir de beaucoup de contraintes de RPG Maker.

## Qu'est ce qu'une commande
Typiquement, une commande n'est rien de plus qu'une action : 
*    Pouvant renvoyer une valeur (par exemple, les coordonnées d'un évènement)
*    Pouvant effectuer quelque chose (par exemple, effacer une image)
*    Pouvant effectuer quelque chose et renvoyer quelque chose

### Taxinomie d'une commande
Une commande est référencée par son nom. Elles sont généralement utilisées dans des appels de scripts. Mais peuvent être utilisée dans des scripts. Il existe plusieurs manière d'appeler une commande : 
*    `command(:nom_de_la_commande, arg1, arg2, arg3 etc.)`
*    `cmd(:nom_de_la_commande, arg1, arg2, arg3 etc.)`
*    `c(:nom_de_la_commande, arg1, arg2, arg3 etc.)`
*    `Command.nom_de_la_commande(arg1, arg2 etc.)`
*    `nom_de_la_commande(arg1, arg2 etc.)` : uniquement dans un appel de script.

Les premières formes permettent aux commandes d'être accessible de partout (si elles le permettent), la dernière n'est utilisable que dans les appels de scripts. Comme les commandes ont été pensées pour n'être utiles que dans des appels de scripts, dans la documentation, j'aurai l'habitude de n'utiliser que la dernière forme. 

### Usage de la documentation
Toutes les commandes sont référencée dans la documentation ([disponible ici](https://github.com/funkywork/RME/blob/master/doc/__command_list.md) ) et sont organisées par catégories. Chaque commande est décrite formellement. 

#### Arguments d'une commande