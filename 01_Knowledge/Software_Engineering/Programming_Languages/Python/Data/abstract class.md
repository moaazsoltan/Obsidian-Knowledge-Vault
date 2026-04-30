---
aliases: f25ad5fc-4463-48ae-9a62-551bb6b553ec
modified: 2026-02-17 11:15:20
---

```python
from abc import ABC, abstractmethod

class AbstractData(ABC):
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        cls._attributes = set()

    @abstractmethod
    def __init__(self, *args, **kwargs):
        pass

    @classmethod
    def add_attribute(cls, attribute):
        cls._attributes.add(attribute)

    @classmethod
    def create(cls, **kwargs):
        instance = cls.__new__(cls)
        for key, value in kwargs.items():
            if key in cls._attributes:
                setattr(instance, key, value)
            else:
                raise ValueError(f"Attribute '{key}' is not allowed for {cls.__name__}")
        return instance

class CustomData(AbstractData):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

# Example usage
CustomData.add_attribute("name")
CustomData.add_attribute("age")

data = CustomData.create(name="John", age=30)
print(data.name)  # Output: John
print(data.age)   # Output: 30

```