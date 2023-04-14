## Functional programming
### Decorator
Les décorateurs permettent de modifier les fonctions à l’aide d’autres fonctions. 

Ceci est idéal lorsque vous devez étendre les fonctionnalités des fonctions que vous ne souhaitez pas modifier.
```py
def decor(func):
    def wrap():
        print("============")
        func()
        print("============")
    return wrap

@decor
def print_text():
    print("Hello world!")

print_text();
```
Nous avons défini une fonction nommée décor qui a un seul paramètre func. À l’intérieur du décor, nous avons défini une fonction imbriquée nommée wrap. La fonction wrap imprimera une chaîne, puis appellera func() et imprimera une autre chaîne. La fonction de décoration renvoie la fonction d’habillage comme résultat.
Nous pourrions dire que la variable décorée est une version décorée de print_text - c’est print_text plus quelque chose. 
En fait, si nous écrivions un décorateur utile, nous pourrions remplacer print_text par la version décorée.

### Map & filter
`map` et le `filter` des fonctions intégrées sont des fonctions d’ordre supérieur très utiles qui fonctionnent sur des listes (ou des objets similaires appelés itérables). 


Le mappage de fonctions prend une fonction et un itérable en tant qu’arguments, et retourne un nouvel itérable avec la fonction appliquée à chaque argument.
```py
def add_five(x):
    return x + 5

nums = [11, 22, 33, 44, 55]
result = list(map(add_five, nums))
print(result)
```
Le filtre de fonction filtre un itérable en supprimant les éléments qui ne correspondent pas à un prédicat (une fonction qui retourne un booléen).

```py
nums = [11, 22, 33, 44, 55]
res = list(filter(lambda x: x%2==0, nums))
print(res)
```
## Classes
### Classmethod
Les méthodes des objets que nous avons examinés jusqu’à présent sont appelées par une instance d’une classe, qui est ensuite transmise au paramètre self de la méthode.

Les méthodes de classe sont différentes - elles sont appelées par une classe, qui est passée au paramètre cls de la méthode. 
Les méthodes de fabrique sont couramment utilisées, qui instancient une instance d’une classe, en utilisant des paramètres différents de ceux habituellement transmis au constructeur de classe. 
Les méthodes de classe sont marquées avec un décorateur de méthode de classe.
```py
'''Example of factory methods'''

class Vehicle:
    def __init__(self, make, model, vehicleclass, fuel):
        self.make = make
        self.model = model
        self.vehicleclass = vehicleclass
        self.fuel = fuel

    def show_info(self):
        print("Make: {0}, model: {1}, class: {2}, fuel: {3}".format(self.make, self.model, self.vehicleclass, self.fuel))

    @classmethod
    def petrol4x4(cls, make, model):
        return cls(make, model, "4x4", "petrol")

    @classmethod
    def dieselvan(cls, make, model):
        return cls(make, model, "van", "diesel")
        
#Usage
a = Vehicle.petrol4x4("Fiat", "500x")
b = Vehicle.dieselvan("Volkswagen", "Transporter")

a.show_info()
b.show_info()

# Continues in reply
```