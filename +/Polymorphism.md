The ability of a variable, function or class to take on multiple forms

```python
class Creature():
    def move(self) -> None:
        print("implement this on a child class")
        
class Duck(Creature):
	def move(self) -> None:
		print("the duck waddles")

class Dragon(Creature):
    def move(self) -> None:
        print("the dragon flies")

class Kraken(Creature):
    def move(self) -> None:
        print("the kraken swims")

creatures: list[Creature] = [Duck(), Dragon(), Kraken()]
for creature in creatures:
    creature.move()
# prints:
# the duck waddles
# the dragon flies
# the kraken swims
```

```python
creatures: list[Creature] = [Duck(), Dragon(), Kraken()]
```
a list of creatures on a map that all have different classes

```python
def move(self) -> None:
		print("")
```
each classes move method is identical
this means all the classes can be treated as the same when it comes to that method
a move method that takes no inputs and returns a print statement

# Parent Class Default Behaviour
choose this if most of your child classes will do the exact same thing e.g. walk at the same speed

**Example:** If you are building a game where 90% of units walk at the same speed, put that logic in the parent. Only the flying or swimming units need to override it.
# Parent Class Abstract Base Class
chosen if the concept is too broad to have standard way of working

**Example:** Think of a `Shape` class with a `calculate_area()` method.

- How do you calculate the area of a "generic shape"? You can't.
- You _must_ know if it's a `Circle` or a `Square` first.
- In this case, using a `NotImplementedError` (or Python's formal `abc` module) is better because it forces the programmer to define the logic in the child class. It prevents you from accidentally calling a method that doesn't actually have a meaningful result yet.