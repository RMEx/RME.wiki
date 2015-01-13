[Retourner à l'index du Wiki](Home)

Ce tutoriel m'a été +- demandé par Ibiky avec l'Event-Extender 4. Voici une suggestion avec RME, l'énoncée à tout de même été simplifiée. 

## Présentation 
L'idée générale est que sur une carte, on peut avoir des tourelles, et des PNJ's. Les tourelles visent les PNJ's et le héros si ces derniers sont dans un périmètres de visibilité des tourelles. On part du principe que ce périmètre vaux 2. La problématique générale est que les tourelles et les PNJ's sont invoqués dynamiquement et que l'on ne peut pas savoir combien de tourelles ou de PNJ's seront présent sur la carte. 

## Structure générale
Les évènements tourelles et Pnj's seront enfait des clônes de deux évènements stockés sur une autre carte. Sur cette autre carte, mon évènement 1 sera un PNJ's par défaut. Dont le simple comportement sera de marcher dans des directions aléatoire, et l'évènement 2 sera une tourelle. Nous nous occuperons de son code plus tard. 

### Invocation des évènements
