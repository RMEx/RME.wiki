[Retourner à l'index du Wiki](Home)

> Les QuickTimeEvent, ou **QTE** consiste à limiter le joueur dans ses actions. Par exemple, un QTE sera l'attente d'une succession de touche dans un bon ordre. RME dispose d'une commande pour faciliter la création de QTE.

##### qte(key, time, *strict)

> Attend la saisie d'une touche pendant une durée donnée. La commande renvoie true si la touche a été saisie, false sinon.

  
> Nom|Type|Description  
--- | --- | ---  
`key`|`Symbol`|Touche qu'il faut presser avant la fin  
`time`|`Fixnum`|Durée  
`*strict`|`Boolean`|Difficulté, si elle vaut true, aucune erreur admise, sinon erreur admises. Par défaut vaut true  

