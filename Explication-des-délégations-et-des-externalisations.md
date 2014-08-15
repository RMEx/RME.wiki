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