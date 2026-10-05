---
up:
  - "[[Python - Anonymous Function]]"
---
### Status:
need more challenges, i think my understanding is good but it may falter in a hard challenge

#### Current Focus:
discerning types like tuples

##### challenge prompt:
create me a challenge based on Learn Functional Programming - Chapter 2. First-Class Functions - Lesson 2. Anonymous Functions (3/10 difficulty) - that worked - (10/10) - slowin me down lol

# 2026-08-05
Ran a simple coding challenge on lambda functions, an easy light refresher, it seems list(map()) is used a lot with lambda functions

asking the same but upping the difficulty

i couldnt remember the type for ()

REALLY struggled with walking through map() and dictionary.get(key, fallback lambda function) and i havent even fixed the challenge yet!

# 2026-08-06
map() runs the transformer(item) once for each item in labels
if transformer has to use the fallback becuase it cant find an entry in transformers becuase the provided operation isnt present becuase it isnt a supported operation (isnt in the style specs list of operations)
then lambda label: label returns the value of the item and its saved in the list to be returned to the main_test.py

so ive got that part understood

so what happens if the right side of transformer does find a lambda within transformers with the correct operation key?
transformer becomes lambda label: prefix + label + prefix
so what gets sent to the list?
prefix + label + suffix
but prefix and suffix are gotten after the the for loop is finished so they are the incorrect values

well the bot had written me a challenge for a part of lambda i hadnt learnt yet!!

you can set a value when creating the lambda function (lambda value, other_value=other_value: ...)
the other_value is stored when the lambda function is created not when its called