---
related:
  - "[[Python]]"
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

