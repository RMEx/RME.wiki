[Retourner à l'index du Wiki](home)

Les interrupteurs locaux ne sont pas une extension de RME, cependant, comme pour les variables et les interrupteurs, ces derniers bénéficient d'une syntaxe allégée. Comme pour l'EventExender, RME est doté de variables locales.

## Les variables locales
> Pour certains, cette partie peut paraître plus abstraite, cependant, je vous assure que les variables locales permettent beaucoup de flexibilités dans la construction de systèmes avec les évènements. 

Une variable locale est presque identique à une variable globales (les variables normales de RPGMaker, accessibles via `V[ID]`), si ce n'est qu'elles sont référencées par 3 ID's et non un seul.
*  L'ID de la map
*  L'ID de l'évènement
*  L'ID de la variable

L'avantage est qu'il est possible de créer une variable en ne spécifiant que son ID à elle, et le script automatisera l'attribution des deux autres ID.  
Quel est l'avantage ? Cela évite la création de variables globales pour des utilisations uniquement au sein d'un évènement, ça permet de copier/coller ses évènements (qui utilisent des variables locales) sans devoir modifier les variables qu'ils utilisent et ça augmente aussi considérablement le nombre de variables disponibles.  
Personnellement, je m'en sers souvent pour stocker des résultats dont je n'ai besoin QUE dans un évènement ou qui sont propres à cet évènement. De plus il est possible d’accéder aux variables d'un autre évènement et même 
d'une autre map car ces adresses sont purement virtuelles, donc il est possible d'associer des variables à des évènements qui n'existent pas.

### Syntaxe des variables locales
A la différence des variables globales, on utilise cette fois `SV[id_de_la_map, id_de_levenement, id]`. `SV` pour `self variables`.   
Comme il a été dit dans le paragraphe précédent, on peut ne spécifier que l'ID d'une variable locale et RME inférera l'ID de l'évènement qui l'appel et l'ID de la carte où se trouve l'évènement.  
Imaginons une carte (numéro 23) sur laquelle on peut trouver plusieurs évènements dont l'évènement 4 qui appellera ces différentes variables locales : 
*    `SV[5]`, comme c'est l'évènement 4 de la carte 23 qui appelle cette variable locale, la variable sera donc la variable `SV[23, 4, 5]`. 
*    `SV[2, 8]`, cette fois on appelle en fait la variable `SV[23, 2, 8]`
*    `SV[12, 3, 1]`, ici toutes les informations sont données, on appelle donc la variable n°1 de l'évènement 3, se trouvant sur la carte numéro 12