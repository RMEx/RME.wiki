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
