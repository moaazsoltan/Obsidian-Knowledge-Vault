---
tags:
  - sum_Types
  - python
  - functional_programming
aliases: a01832db-a23e-4c0c-bed5-da8b3fdb931d
created: 2025-08-20 02:11:12
modified: 2025-08-20 02:11:12
visit-later: true
parent:
---
# `= this.file.name`
# Sum Types Practice

Doc2Doc should be able to prepare and export a CSV file of whatever data you input. Comma-Separated Values are a ubiquitous text format that allows for information to be structured in a table. There is usually a header row, followed by data rows. Within rows, items are separated by commas.

## Assignment

Complete the `get_csv_status` function. It should use a match case statement to select the correct response depending on the status of the export operation. Create functions to handle each operation as follows:

1. [ ] `PENDING`: return a tuple with the string `"Pending..."` and the data converted from a list of lists of anything, to a list of lists of strings.
    1. [ ] Try to use nested map functions to convert the data items into strings.
    2. [ ] Remember to convert from a map object back into a list.
2. [ ] `PROCESSING`: return a tuple with the string `"Processing..."` and the data converted from a list of lists of strings into one string in CSV format.
    1. [ ] For each list of strings, combine the strings with `join` with commas inbetween to form a row.
    2. [ ] For each row string, combine the strings with `join` with newlines `"\n"` inbetween to form a table.
3. [ ] `SUCCESS`: return a tuple with the string `"Success!"` and simply return the data as is.
4. [ ] `FAILURE`: return a tuple with the string `"Unknown error, retrying..."` and the data after it has been prepared and processed into a CSV string, by combining the steps for `Pending` and `Processing`.
5. [ ] Any Other Status: raise an `Exception` with the string `"unknown export status"`.

```python
from enum import Enum


class CSVExportStatus(Enum):
    PENDING = 1
    PROCESSING = 2
    SUCCESS = 3
    FAILURE = 4


def get_csv_status(status, data):
    match(status):
        case(CSVExportStatus.PENDING):
            return ("Pending...", list(map(lambda x: list(map(lambda y: str(y), x)), data)))
        case(CSVExportStatus.PROCESSING):
            return ("Processing...", "\n".join(list(map(lambda x: ",".join(list(map(lambda y: str(y), x))), data))))
        case(CSVExportStatus.SUCCESS):
            return ("Success!", data)
        case(CSVExportStatus.FAILURE):
            listed_data = list(map(lambda x: list(map(lambda y: str(y), x)), data))
            return ("Unknown error, retrying...","\n".join(list(map(lambda x: ",".join(list(map(lambda y: str(y), x))), listed_data))))
        case _:
            raise Exception("unknown export status")
```