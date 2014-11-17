[Retourner à l'index du Wiki](Home)

Il arrive parfois que l'on désire appliquer une action sur certains évènements en particulier mais à la volée. Par exemple j'aimerais que si je clique sur l'évènement 1 ou l'évènement 2, il saute sur place. Il est évidemment possible de le réaliser avec des conditions, cependant, toutes les commandes qui effectuent une action sur un évènement peuvent, plutôt que prendre leur ID (et donc n'être appliqué que sur un seul évènement), prendre une construction un peu particulière qui est un **sélecteur**.

Prenons par exemple la commande : 
>  **[mouse_click_event?(events)](https://github.com/funkywork/RME/blob/master/doc/command_event.md#mouse_click_eventevents)**

   > Renvoie true si la souris clique un évènement du sélecteur passé en argument

   > Nom|Type|Description  
     --- | --- | ---  
    `events`|`Selectors`|Selecteur d'évènements  

Cette commande renvoie `true` si au moment de son appel, la souris clique sur un évènement passé en argument. Donc cette expression est tout à fait valide : `mouse_click_event?(1)` et renverra `true` si la souris clique sur l'évènement 1. (`false` sinon).