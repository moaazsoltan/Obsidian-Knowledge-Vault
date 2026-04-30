---
aliases: 1a7067bf-a64e-4a30-98e6-f659f0a66291
modified: 2026-02-17 11:15:13
---
```python

class Employee(Enum):
    """Employee type"""

    CEO = auto()
    MANAGER = auto()
    SALES = auto()
    ENGINEER = auto()
    MARKETING = auto()
    ACCOUNTING = auto()
    IT = auto()
    HR = auto()
    OTHER = auto()
```

```python
from enum import Enum

class Employee:
    def __init__(self, name):
        self.name = name

class CEO(Employee):
    def describe(self):
        return f"{self.name} (CEO): Makes big decisions"

class Manager(Employee):
    def describe(self):
        return f"{self.name} (Manager): Leads a team"

class EmployeeType(Enum):
    CEO = CEO
    MANAGER = Manager

    @classmethod
    def create_employee(cls, emp_type, name):
        return cls[emp_type].value(name)  # Instantiates the class

# Usage:
ceo = EmployeeType.create_employee("CEO", "Elon Musk")
print(ceo.describe())  # "Elon Musk (CEO): Makes big decisions"
```
