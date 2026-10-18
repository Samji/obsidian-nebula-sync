---
related:
  - "[[Efforts/On/Python]]"
  - "[[Object Oriented Programming]]"
---
Compose Functions instead of mutating state

```python
# Object Oriented Programming
car = create_car()
car.add_gas(10)
car.clean_windows()

# Functional Programming
return clean_windows(add_gas(create_car()))
```

the state of car is never mutated - this is the principle of [[Immutability]]
rather we compose new functions that return new values

```python
def stylize_title(document: str) -> str:
    return add_border(center_title(document))


def center_title(document: str) -> str:
    width = 40
    title = document.split("\n")[0]
    centered_title = title.center(width)
    return document.replace(title, centered_title)


def add_border(document: str) -> str:
    title = document.split("\n")[0]
    border = "*" * len(title)
    return document.replace(title, title + "\n" + border)
```

Functions are just values like strings, integers or objects:
```python
from collections.abc import Callable

def add(x: int, y: int) -> int:
	return x + y
	
print(add(2, 5))
#7

addition: Callable[[int, int], int] = add
print(addition(2, 5))
#7
```

Functions can be passed into other functions as parameters showing the function can be passed around, stored and later invoked

[[first-class functions]] - a function that is treated like any other value - a property of the language
**higher-order function** - a function that accepts another function as an argument or returns a function - a property of a specific function

[[Python - Anonymous Function|Anonymous functions]]