---
related:
  - "[[Python Dictionaries]]"
  - "[[Python - Anonymous Function]]"
  - "[[Python - Built-in Functions - map]]"
---
Complete these two functions:

- `format_adventurer_names(records)` returns each adventurer's name formatted as `"first_name last_name"`.
- `adjust_adventurer_scores(records, bonus)` returns each adventurer's score increased by `bonus`.

Each record is a dictionary containing `first_name`, `last_name`, and `score`.

Use `map` with a `lambda` expression in both functions. Convert each `map` result into a list. Do not use explicit loops.

Empty input should return an empty list.

```python
adventurers = [
    {"first_name": "Mira", "last_name": "Vale", "score": 80},
    {"first_name": "Dax", "last_name": "Stone", "score": 65},
]

format_adventurer_names(adventurers)
# ["Mira Vale", "Dax Stone"]

adjust_adventurer_scores(adventurers, 10)
# [90, 75]
```

-----
```python
def format_adventurer_names(records):
	return list(map(lambda ..., records))
```

adventurers is a list of dictionaries
in a for loop I can access the value of key "first_name" like so:
```python
for adventurer in adventurers:
```
how would I do it in a lambda function?
```python
return list(map(lambda records["first_name"], ...: records
```
ERROR - can't pull that as a parameter as it doesnt exist

No, you assign each entry that's sent to the lambda as adventurer then you can call the keys value from the provided dictionary
```python
return list(map(
	lambda adventurer: f"{adventurer["first_name"]} {adventurer["last_name"]}"
	))
```