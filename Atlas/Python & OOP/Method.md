A [[#Basic Method Example|method]] is a function that's tied directly to a [[Class]] and has access to its properties
- defined within the [[Class]] declaration
- called directly on an [[Object]] instance using dot notation
- often don't return anything because they can mutate (update) the properties of the [[Object]] instead
- [[#Getter Method Example|Getter Methods]] are examples of methods that return a calculated value based on the properties of the object
- functions and methods are first-class objects - they can be stored in variables, passed around and compared
- the name is the recipe - the () actually cooks it and returns a result

# Basic Method Example
```python
class Soldier
	health: int = 5
	def take_damage(self, damage: int) -> None:
		self.health -= damage
		
soldier_one = Soldier()
soldier_one.take_damage(2)
```

# Getter Method Example
```python
class Soldier:
    armor: int = 2
    num_weapons: int = 2

    def get_speed(self) -> int:
        speed = 10
        speed -= self.armor
        speed -= self.num_weapons
        return speed

soldier_one = Soldier()
print(soldier_one.get_speed())
# prints "6"
```

![[x/HTML/methods-explainer.html|700x1200]]
