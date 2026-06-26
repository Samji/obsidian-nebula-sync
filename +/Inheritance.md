Unique to class-based languages like Python, Java and Ruby
Inheritance allows a child class to inherit properties and methods from a parent class

```python
class Aircraft:
    def __init__(self, height: int, speed: int) -> None:
        self.height = height
        self.speed = speed

    def fly_up(self) -> None:
        self.height += self.speed
```

```python
class Helicopter(Aircraft):
    def __init__(self, height: int, speed: int) -> None:
        super().__init__(height, speed)
        self.direction = 0

    def rotate(self) -> None:
        self.direction += 90
        
class Jet(Aircraft):
    def __init__(self, speed: int) -> None:
        # Jets always start on the ground
        super().__init__(0, speed)

    def go_supersonic(self) -> None:
        self.speed *= 2
```

```python
class Helicopter(Aircraft):
```
make Helicopter a child class of Aircraft

```python
super().__init__(name)
```
call the aircraft constructor

```python
super().__init__(0, speed)
```
not too sure but just to show you don't have to send the childs classes parameters you can send set values for example