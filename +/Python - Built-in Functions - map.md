---
tags:
  - Python
  - First-Class-Function
---
```python
map(function, iterable)
```
Return an iterator that applies function to every item of iterable, yielding the results

# Flashcards

Why is map() considered a higher-order function?
?
Because it takes a function as one of its arguments
map() is higher-order because it accepts a function as an input. It returns a map object (an iterator), not a function.
<!--SR:!2026-08-31,3,250-->

What happens the moment you write doubled = map(lambda x: x * 2, [1, 2, 3]), before anything else runs?
?
Nothing is computed — a map object is created holding func and iter([1,2,3])
map() is lazy — creating the map object does zero work on the values. It just stores references to func and the iterable's iterator.
<!--SR:!2026-08-29,1,230-->

letters_iter = iter(['a','b']); shouted = map(str.upper, letters_iter). After calling next(shouted) once, what state is letters_iter in?
?
Advanced by one — its internal position pointer now points past index 0
shouted holds a reference to letters_iter itself, not a copy. Advancing shouted advances the shared iterator, so letters_iter's position moves too.
<!--SR:!2026-08-28,0,230-->

letters_iter = iter(['a','b','c']); shouted = map(str.upper, ['a','b','c']) — note map() was built from a fresh list literal, not letters_iter. What does next(letters_iter) return first?
?
'a' — letters_iter is a totally separate iterator with its own counter starting at 0
Since shouted wraps a fresh list literal, letters_iter is a completely independent object with its own internal counter. It hasn't been touched, so next() returns the untouched first item, lowercase 'a'.
<!--SR:!2026-08-29,1,230-->

What actually happens when you call next() on an iterator that has already produced every item?
?
It raises StopIteration
Once exhausted, calling next() raises StopIteration. Constructs like for loops and list() catch this signal automatically to know when to stop pulling.
<!--SR:!2026-08-29,1,230-->