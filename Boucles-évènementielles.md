> *Attention*, cette fonctionnalité n'est disponible que depuis `RME 2.1.0` et est encore en 
> phase d'incubation. N'hésitez pas à faire 
> [remonter des rapports de bugs](https://github.com/RMEx/RME/issues/new/choose) si vous découvrez 
> un problème à l'usage !

Quand on construit des systèmes évènementiels, on manipule très souvent des boucles. Même si les boucles RPGMaker permettent de faire énormément, elles sont tout de même très verbeuses. En effet, on ne dispose que de deux primitives pour construire des boucles : 
- `Créer une boucle` ;
- `Sortir de la boucle` (ou encore `Aller à l'étiquette`).

Dans beaucoup de cas, c'est parfaitement suffisant. Par exemple si je veux effectuer un système complexe en évènement, il est possible d'économiser les pages en respectant cette structure : 

![Un système classique](http://rmex.github.io/images/loop-1.png)