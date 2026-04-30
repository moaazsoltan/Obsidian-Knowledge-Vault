---
aliases: 05e422d5-0f6b-4533-9b6d-cde4dbda44ff
modified: 2026-02-17 11:16:01
---
# What is property Based testing?
In property based testing you test a property instead of values and quantity. Property tests, check specific characteristics
Reference: Quick check framework Haske
- Check the length property of a string after a encode and decode function
- Check the length property of a list after it has been sorted
# Terminology
strategy, hypothesis, draw
# Implementation Examples

##  Example (Simple ascii encoding)
### Code Module
```python
from ascii import from_ascii_codes, to_asii_code

from hypothesis import example, given, settings
from hypothesis.strategies import text

@given(text())
@example("")
@settings(max_examples=100)
def test_decode_inverts_encode(test_str:str)-> None:
    assert from_ascii_codes(to_asii_code(test_str)) == test_str


@given(text())
def test_list_length_same_as_input_str(test_str:str)->None:
    encoded = to_asii_code(test_str)
    assert len(encoded) == len(test_str)
```

### Test
```python
from ascii import from_ascii_codes, to_asii_code

from hypothesis import example, given, settings
from hypothesis.strategies import text

@given(text())
@example("")
@settings(max_examples=100)
def test_decode_inverts_encode(test_str:str)-> None:
    assert from_ascii_codes(to_asii_code(test_str)) == test_str


@given(text())
def test_list_length_same_as_input_str(test_str:str)->None:
    encoded = to_asii_code(test_str)
    assert len(encoded) == len(test_str)
```


## Example (Office)
### Module Code
```python
import random
from enum import Enum, auto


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


def generate_random_team(size: int) -> list[Employee]:
    """Generate a random team with exactly one CEO."""
    if size <= 0:
        raise ValueError("Team size must be greater than 0.")

    # team members without CEO
    team_no_ceo = list(Employee)
    team_no_ceo.remove(Employee.CEO)

    # generate a random team with one CEO
    team = [Employee.CEO]
    for _ in range(size - 1):
        team.append(random.choice(team_no_ceo))
    return team


def fire_random_employee(team: list[Employee]) -> None:
    """Fire a random employee from the team and the CEO last."""

    # create a copy of the team without the CEO
    team_no_ceo = team.copy()
    team_no_ceo.remove(Employee.CEO)

    if len(team_no_ceo) > 0:
        # remove a random employee from the team
        team.remove(random.choice(team_no_ceo))
    else:
        # remove the CEO from the team
        team.remove(Employee.CEO)
```
### Test
```python
from typing import Callable
from hypothesis import example, given, settings
from hypothesis.strategies import integers, composite, SearchStrategy
import pytest

from office import generate_random_team, fire_random_employee, Employee

#composite allows us to generate our own data using a function
@composite
def teams(draw: Callable[[SearchStrategy[int]], int], min_size: int = 1, max_size: int = 10):
    rand_val = draw(integers(min_value=min_size, max_value=max_size))
    return  generate_random_team(rand_val)    

@given(integers(max_value=0))
def test_negative_size(team_size: int):
    with pytest.raises(ValueError):
        generate_random_team(0)

@given(integers(min_value=1, max_value=20))
def test_team_size(team_size: int):
    assert len(generate_random_team(team_size)) == team_size

@given(integers(min_value=1, max_value=20))
def test_team_has_ceo(team_size: int):
    team = generate_random_team(team_size)
    assert Employee.CEO in team

@given(teams())
def test_team_has_ceo_with_composite_team_generator(team: list[Employee]):
    assert Employee.CEO in team

@given(integers(min_value=1, max_value=20))
def test_fire_employee(team_size: int):
    team=generate_random_team(team_size)
    team_copy = team.copy()
    fire_random_employee(team_copy)
    assert len(team_copy) == len(team) - 1
```
