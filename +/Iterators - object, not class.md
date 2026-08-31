The class defines the capability, the object holds the state

```python
class MyListIterator:
	def __init__(self, data):
		self._data = data # reference back to the box of donuts
		self._index = 0 # where we are right now
		
	def __next__(self):
		if self._index >= len(self._data):
			raise StopIteration 
		value = self._data[self._index]
		self._index += 1
		return value
		
	def __iter__(self):
		return self
```

```python
box_of_donuts = ["chocolate donut", "raspberry donut", "custard donut"]
my_inventory = MyListIterator(box_of_donuts)

print(type(my_inventory)) # <class '__main__.MyListIterator'>
```

MyListIterator - the class the blueprint
my_inventory - the object the instance of the class - one specific iterator

say my_inventory has an index of 0
next(my_inventory) would return the value of
```python
self._data[0]
```
returning the value from the iterable at the position requested
then the index would be increased ready for the next loop

```python
box_of_donuts = ["chocolate", "raspberry", "custard"]
munch_squad = map(str.upper, box_of_donuts)
```

munch_squad holds:
- a reference to str.upper
- a reference to iter(box_of_donuts)

iter(box_of_donuts) is the one holding index and the pointer back to box_of_donuts

