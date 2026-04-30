---
aliases: 584062cd-49cf-44a3-914b-0e87582e841e
modified: 2026-02-17 11:15:09
---
```python
from fuel import convert, gauge
import pytest


def test_zero_error():
    assert convert("3/4") == 75
    assert convert("2/4") == 50
    with pytest.raises(ZeroDivisionError):
        convert("1/0")
    with pytest.raises(ZeroDivisionError):
        convert("2/0")


def test_value_error():
    with pytest.raises(ValueError):
        convert("f/2")
    with pytest.raises(ValueError):
        convert("2/f")


def test_gauge_E():
    assert gauge(1) == "E"
    assert gauge(0) == "E"


def test_gauge_F():
    assert gauge(99) == "F"
    assert gauge(100) == "F"


def test_print_percentage_value():
    assert gauge(89) == "89%"
    assert gauge(50) == "50%"

def test_invalid_input():
    with pytest.raises(SystemExit):
        convert("@31")
```

