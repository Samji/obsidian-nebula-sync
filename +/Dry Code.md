---
up:
  - "[[Object Oriented Programming]]"
---
"Don't Repeat Yourself" (DRY). It means that, when possible, you should _avoid writing the same code in multiple places_. Repeating code can be bad because:

- If you need to change it, you have to change it in multiple places
- If you forget to change it in one place, you'll have a bug
- It's more work to write it over and over again

```python
soldier_one_dps = soldier_one["damage"] * soldier_one["attacks_per_second"]
soldier_two_dps = soldier_two["damage"] * soldier_two["attacks_per_second"]
```

```python
soldier_one_dps = get_soldier_dps(soldier_one)
soldier_two_dps = get_soldier_dps(soldier_two)
```

```python
def get_soldier_dps(Soldier) -> int:
    return Soldier["damage"] * Soldier["attacks_per_second"]
```

