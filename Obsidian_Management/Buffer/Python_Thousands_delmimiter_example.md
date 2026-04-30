---
tags:
  - python
  - numbers
aliases: cd2e7f16-17ed-43e8-88ee-080ab5551795
created: 2025-07-06 00:42:16
modified: 2025-07-06 00:42:16
visit-later: true
parents: '`= this.file.inlinks.map(l => l.file.link).join(", ")`'
children: 
updated: 2025-11-24T21:41
---
```python
def main():
    calculate_dps(8_000_000, 45)
    calculate_dps(10_000_000, 49)


# Don't edit below this line


def calculate_dps(damage, time):
    dps = damage / time
    print(f"Damage per second: {dps}")
    print("=====================================")


main()
```