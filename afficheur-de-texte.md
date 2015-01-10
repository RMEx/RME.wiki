[Retourner à l'index du Wiki](Home)

Cette partie présente un usage de la base de données et de deux de ses tables internes (donc définie par RME et pas par un utilisateur). 

## L'afficheur de textes à l'écran
RME possède une série de commandes pour [afficher du texte à l'écran](https://github.com/funkywork/RME/blob/master/doc/command_text.md). Ces commandes requiert parfois l'usage d'un profil et/ou de couleurs. Les profils et les couleurs sont stockés dans la base de données statique pour être facilement définissables et modifiables. Nous allons voir comment créer des couleurs et des profils de textes.

> Lors de l'exécution du jeu (en mode éditeur), RME construit, si elles n'existent pas, la table `IColor` et `ITextProfile`. En général, lorsqu'une table commence par `I`, c'est que c'est une table qui sert le système. C'est dans ces tables qu'il est possible de définir des couleurs ou des profiles de textes. 

### Créer une couleur 
Premièrement, voyons le schéma de la table `IColor` : 

```ruby
class IColor < Static::Table
  pk string :name
  integer :red
  integer :green
  integer :blue
  integer :alpha
end
```

Cette table est dôté d'un champ de type chaine de caractère, correspondant au nom, qui est aussi la clé primaire, et de quatre champs entiers correspondant respectivement aux valeurs de rouge, vert, bleu et à la valeur de transparence (255 étant opaque, 0 étant invisible). Pour ajouter une couleur, il suffit donc de se rendre dans le fichier `Database/tables/IColor.csv` (en ouvrant le fichier, vous devriez voir que des couleurs ont déjà été enregistrées) et d'ajouter une ligne, de cette manière : 

![Un petit gif](http://biloucorp.com/BCW/Nuki/RME/exColor.gif)
 
En exécutant votre projet (depuis l'éditeur) les deux couleurs auront étés ajoutés dans la liste des couleurs disponibles.

### Construction d'un profil

![Un petit gif](http://biloucorp.com/BCW/Nuki/RME/exProfil.gif)