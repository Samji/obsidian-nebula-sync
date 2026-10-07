---
up:
  - "[[Efforts/On/Python]]"
---
Tuples are used to store multiple values in a single variable
A tuple is a collection which is `ordered` and `unchangeable`

```python
thistuple = ("apple", "pear", "strawberry")
```

Accessing Items in a Tuple: Indexing 
```python
x = tuple_object[index]
y = tuple_object[-index]

# At Index 2 theres a list in this tuple
# You can access the value at a position in the list as follows
tuple_with_list_included = ("John",36,("Django", "Python", "Flask"))
z = tuple_with_list_included[2][1]
```

lists are muttable! so the values of the list in the above code can be altered!

Unpacking
