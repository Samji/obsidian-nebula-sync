---
up:
  - "[[Efforts/On/Python]]"
---
Used to store data values in `key` -> `value` pairs.
Dictionaries are a great way to store groups of information

```python
# use curly braces
# add key-value pairs
car = {
  "brand": "Toyota",
  "model": "Camry",
  "year": 2019,
}
```

`car` variable is assigned to a dictionary `{}` containing the keys `brand`, `model` and `year`.

to return a value:
```python
print(car["make"])
```

A dictionary doesn't need to be created populated with values:

```python
full_names = ["jack bronson", "jill mcarty", "john denver"]

names_dict = {}
for full_name in full_names:
    # .split() returns a list of strings
    # where each string is a single word from the original
    # name_parts becomes a list of individual name parts
    name_parts = full_name.split()

    # here we update the dictionary
    # creates a key from the value of name_parts at position 0
    # creates a value from the value of name_parts at position 1
    names_dict[name_parts[0]] = name_parts[1]

print(names_dict)
# Prints: {'jack': 'bronson', 'jill': 'mcarty', 'john': 'denver'}
```

assigning a value to an existing key updates the value

how to delete a key:
```python
del car["year"]
```