[Retourner à l'index du Wiki](Home)

Ce tutoriel m'a été +- demandé par Ibiky avec l'Event-Extender 4. Voici une suggestion avec RME, l'énoncée à tout de même été simplifiée. 

## Présentation 
L'idée générale est que sur une carte, on peut avoir des tourelles, et des PNJ's. Les tourelles visent les PNJ's et le héros si ces derniers sont dans un périmètres de visibilité des tourelles. On part du principe que ce périmètre vaux 2. La problématique générale est que les tourelles et les PNJ's sont invoqués dynamiquement et que l'on ne peut pas savoir combien de tourelles ou de PNJ's seront présent sur la carte. 

L'évènement 1 sera nommé `allied` et l'évènement 2 sera nommé `tower`.

## Structure générale
Les évènements tourelles et Pnj's seront enfait des clônes de deux évènements stockés sur une autre carte. Sur cette autre carte, mon évènement 1 sera un PNJ's par défaut. Dont le simple comportement sera de marcher dans des directions aléatoire (ou en suivant le héros :) ), et l'évènement 2 sera une tourelle. Nous nous occuperons de son code plus tard. 

### Invocation des évènements
Une fois arrivé sur la carte, il faut invoquer les évènements. On va invoquer, par exemple 4,5 alliés et 2 tourelles. Pour ce faire, on fait un évènement automatique (car on ne peut pas invoquer n'évènement dans un processus parallèle qui boucle) et on crée les commandes suivantes : 

```ruby
Appeler Script : invoke_event(33, 1, fresh_event_id, 1, 1)
                 invoke_event(33, 1, fresh_event_id, 1, 2)
                 invoke_event(33, 1, fresh_event_id, 1, 3)
                 invoke_event(33, 1, fresh_event_id, 1, 4)
                 invoke_event(33, 1, fresh_event_id, 1, 5)
                 invoke_event(33, 1, fresh_event_id, 1, 6)

                 invoke_event(33, 2, fresh_event_id, 5, 6)
                 invoke_event(33, 2, fresh_event_id, 11, 4)

Effacer l'évènement
```

La commande `fresh_event_id` garantit qu'aucun évènement n'ait le même ID. On place les 6 alliés et les deux tourelles.

### Comportement des tourelles
