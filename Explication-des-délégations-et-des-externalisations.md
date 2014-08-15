Dans cette section, nous allons évoquer deux concepts permettant, dans certains cas, de diminuer fortement votre nombre de ligne. Il s'agit des délégations, pour déléguer à un attribut, une méthode, et des externalisation, pour importer un objet Callable comme une méthode de la classe.

## Délégation
La délégation consiste à déléguer, au sein d'une classe, une méthode pointée par une instance. Par exemple, imaginons ces deux classes : 

```ruby
# Représente un simple véhicule capable 
# de klaxonner
class Vehicule
  def klaxonner
    p "Pouuuuuet Pouuuuuuet"
  end
end

# Humain conduisant 
class Conducteur 
  def initialize
    @vehicule = Vehicule.new
  end
end
```

> Comment faire pour que le conducteur puisse klaxonner? 

Il existe plusieurs manière. La première serait de rendre l'attribut `@vehicule` accessible, au moyen de `attr_reader`. Et il suffirait de faire `monInstanceDeConducteur.vehicule.klaxonner`. Ou alors créer une méthode qui appellerait la méthode klaxonner du véhicule. Par exemple : 

```ruby
# Humain conduisant 
class Conducteur 
  def initialize
    @vehicule = Vehicule.new
  end
  def klaxonner
    @vehicule.klaxonner
  end
end
```
### Usage des délégate
Le SDK de RME propose une alternative tout de même plus élégante. Il s'agira de spécifier, directement dans la classe que l'on délègue la méthode klaxonner à une instance pointée. Sa forme est :  
`delegate :attribut, :methode_pointée`

```ruby
# Humain conduisant 
class Conducteur 
  delegate :@vehicule, :klaxonner
  def initialize
    @vehicule = Vehicule.new
  end
end
```
A l'usage, il est possible de faire : `instanceDeConducteur.klaxonner`.
Il est possible d'ajouter un paramètre à la méthode `delegate` qui changera le nom de la méthode au moment de la délégation. Par exemple : 


```ruby
# Humain conduisant 
class Conducteur 
  delegate :@vehicule, :klaxonner, :faire_pouetpouet
  def initialize
    @vehicule = Vehicule.new
  end
end
```
Qui s'utilisera de cette manière : `instanceDeConducteur.faire_pouetpouet`.  
Bien sûr, il est possible de pointer vers une méthode plutôt qu'un attribut. Par exemple, ce code est aussi valide : 

```ruby
# Humain conduisant 
class Conducteur 
  attr_reader :vehicule
  delegate :vehicule, :klaxonner
  def initialize
    @vehicule = Vehicule.new
  end
end
```

### Déléguer les accesseurs et les mutateurs