[Retourner à l'index du Wiki](home)

Comme les variables sont affichables dans les messages, il est aussi possible d'afficher les labels, les labels locaux et évidemment les variables locales. Pour ce faire, il suffit de précéder leur appel par `\`. Exactement comme pour les variables normales. Par exemple 
```ruby
Afficher_message "Bonjour, la variable locale 1,2,5 = \SV[1,2,5] et 
                  le label :salut vaut : \L[:salut]"
```

Comme dans un appel de script, vous pouvez spécifier partiellement les arguments pour les éléments locaux. 