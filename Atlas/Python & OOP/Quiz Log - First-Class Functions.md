---
up:
  - "[[first-class functions]]"
---
### Status:
my understanding of functions as values is good
what needs to improve:
- tracing habit (interviews with tracing is great for this)

#### Current Focus:
Tracing habit - assignment vs. call:
1. What value is on the right side of =?
2. what type is that value?
3. Can that type be called with `()`?

Example:
```python
def double(n):
	return n * 2

#A
result = double(4)

#B
result(2)
```
A
- double is of type function so can be called with ()
- double(4) calls the function and returns the value 8
- the type of that value is Int therefore result is an integer

B
- result is of type int
- int cannot be called with () so Python raises a TypeError

# 2026-08-04
Quizzed on functions as values (first class functions): storing a function in a variable without calling it, and the difference between a variable that refers to a function versus one that holds a functions return value. Worked through why `result = double(4)` makes `result` an `int`, not a reference to `double` - so `result(2)` isn't valid since integers aren't callable.

Minor terminology fix: Python's type is `int`, not "integer" - worth remembering the exact type name going forward

ran an interview with boots to trace the code of a python script stating the resulting value or role and type of a number of variables and whether they could be invoked with ()
it was difficult to trace but I got it right with excellent tracing!

I used pyscript to check my understanding of types

