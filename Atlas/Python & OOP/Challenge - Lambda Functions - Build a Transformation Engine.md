---
up:
  - "[[Quiz Log - Anonymous Functions]]"
URL: https://www.boot.dev/challenges/9bb8d86d-4b16-4b7e-9f2b-bb26b7f23192
---
```python
run_case = ([1, 5], [("add", 3), ("multiply", 2)], [8, 16], False)
run_case = (values,        specifications,        expected, expects_error)
correct = test(*run_case) # unpacks the run_case
def test(values, specifications, expected, expects_error)
result = apply_transformations(values, specifications)

values = [1, 5]
specifications = [("add", 3), ("multiply", 2)]

apply_transformations([1, 5], [("add", 3), ("multiply", 2)])

definately want to find a transform based on name
```
