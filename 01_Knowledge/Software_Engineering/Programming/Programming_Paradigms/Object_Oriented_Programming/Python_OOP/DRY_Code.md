---
tags:
  - clean_code_principles
aliases: 5320ae0b-0dd9-41df-a267-5174a34a2b4c
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:24
---
# DRY Code

Another "rule of thumb" for writing maintainable code is "Don't Repeat Yourself" (DRY). It means that, when possible, you should _avoid writing the same code in multiple places_. Repeating code can be bad because:

- If you need to change it, you have to change it in multiple places
- If you forget to change it in one place, you'll have a bug
- It's more work to write it over and over again

## Assignment

Your manager noticed that "Age of Dragons" has a lot of repetitive code. She's asked you to update the `fight_soldiers` function so that the [DPS](https://www.dictionary.com/browse/dps) (damage-per-second) calculation is only written once.

Notice how these two lines are practically identical:

```python
soldier_one_dps = soldier_one["damage"] * soldier_one["attacks_per_second"]
soldier_two_dps = soldier_two["damage"] * soldier_two["attacks_per_second"]
```

1. [ ] Create a new function called `get_soldier_dps` that takes a soldier and returns its DPS using the same logic as the lines above.
2. [ ] Replace the two lines above with calls to `get_soldier_dps`.

_The soldier with the greater DPS will win the fight!
