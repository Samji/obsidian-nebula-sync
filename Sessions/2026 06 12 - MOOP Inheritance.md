Non-OOP languages like Rust and Go support encapsulation and abstraction but inheritance is unique to class-based languages - Python, Ruby Java

Inheritance - allows child objects to inherit properties from parent objects

'A' should only inherit from 'B' if 'A' is always a 'B'

An example would be ...
trying to think of a good example
from the course - every crossbowman is an archer but not every archer is a crossbowman
but then it goes higher and inherits from class Human - but not every archer is a human right?
so then.. where does it stop?
where does everything get its name from? Entity?
Entity -> Human -> Archer -> Longbowman
Entity -> Elf -> Archer -> Crossbowman
Entity -> Orc -> Wacker -> Big Stick Wacker

I digress


```py
class Aircraft:
    def __init__(self, height: int, speed: int) -> None:
        self.height = height
        self.speed = speed

    def fly_up(self) -> None:
        self.height += self.speed
```

```py
class Helicopter(Aircraft):
    def __init__(self, height: int, speed: int) -> None:
        super().__init__(height, speed)
        self.direction = 0

    def rotate(self) -> None:
        self.direction += 90
```

```py
class Crossbowman(Archer)
super().__init__(num_arrows,rank)
```

those are the two things that distinguish a child's parent class relationship
super() method returns a proxy of the parent class..

woah stop there
calling it a proxy:
- automatic self - when using super() python automatically passes the self argument in the parameters
- method resolution order (MRO) - in complex programs where a class might inherit from multiple parents

Parent classes can be long AND WIDE!

```py
class Fruit:
    def eat(self):
        print("Mmm, nutritious")

class GreenThing:
    def get_color(self):
        print("It's green!")

# Wide inheritance: Apple inherits from BOTH
class Apple(Fruit, GreenThing):
    pass

granny_smith = Apple()
granny_smith.eat()        # From Fruit
granny_smith.get_color()  # From GreenThing
```

Apple inherits from two different branches
how dare python developers break that sacred structure of the tree!
if two parent classes have the same method and you call it in the child class - how does python know which method to use?

```py
class Apple(Fruit, GreenThing):
```

python reads it left to right to work out wich has a higher priority and thus runs the method from the first parent class