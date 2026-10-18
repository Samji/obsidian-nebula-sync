---
up:
  - "[[Efforts/On/Python]]"
---
A function defined without being bound to a name at creation time

lambda - Python's specific syntax for implementing that concept

#### Syntax
simple example: **num -> num2** a lambda function that squares a number
```python
lambda num: num ** 2
```

lambda - keyword - tells python we are defining a lambda function
num: - param(s) - must be followed by a colon and separated by a comma
num ** 2 - operation

lambda functions
- can have multiple parameters
- must be written on a single line of code
- automatically returns the result of its operation - no need for an explicit return statement
- don't have a name

### why use anonymous functions?
```python
def square(num):
	return num ** 2

def cube(num):
	return num ** 3

def transform_list(nums_list, transform_item):
	transformed_0 = transform_item(nums_list[0])
	transformed_1 = transform_item(nums_list[1])
	return [transformed_0, transformed_1]

my_list = [2, 3]
transform_list(my_list, square)
# [4, 9]
```

firstly we defined my_list to only pass it as an argument to transform_list - its used no where else
to save a variable assignment we can directly pass in the list

```python
def square(num):
	return num ** 2

def cube(num):
	return num ** 3

def transform_list(nums_list, transform_item):
	transformed_0 = transform_item(nums_list[0])
	transformed_1 = transform_item(nums_list[1])
	return [transformed_0, transformed_1]

transform_list([2, 3], square)
# [4, 9]
```

similarly we defined the cube and square functions only to pass them as arguments in the transform_list function call
to avoid these definitions we can write a lambda function for these operations directly in the transform_list function call

lambda functions are useful for this purpose - a simple helper function
utilising a lambda function in the transform_list function call, we make it clear the operation is only needed inside the function - **no where else**
```python
def transform_list(nums_list, transform_item):
	transformed_0 = transform_item(nums_list[0])
	transformed_1 = transform_item(nums_list[1])
	return [transformed_0, transformed_1]

transform_list([2, 3], lambda num: num **2)
# [4, 9]
```