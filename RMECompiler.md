Dans le cadre de la production de RME, nous sommes amené à utiliser plusieurs fichiers distincts (pour éviter de tout programmer dans un seul énorme script, comme c'était le cas dans l'Event Extender 4).
Pour éviter de devoir, chaque fois copier/coller les scripts que nous modifions (et perdre en productivité), nous avons créé un outil pour décrire une bibliothèque et l'inclure automatiquement dans un projet RPGMaker VXAce.
Cet outil peut devenir une manière propre de gérer ses inclusions de script, en règle générale et offre deux modes de compilation.

##Configuration des scripts du projet
Une bibliothèque est unique et correspond à l'intégralité des scripts externes ajoutés à RPG maker.
> Rassurez-vous, vous ne devez pas spécifier TOUS les scripts externes que vous utilisez car le compilateur s'arrange pour conserver vos scripts et ajouter la bibliothèque au bon endroit.

Une bibliothèque est un fichier `CompilerInfo.rb` situé dans le répertoire du compilateur. Pour RME, ce répertoire est `compiler\`. C'est dans ce fichier que vous décrirez votre bibliothèque à inclure.
