---
aliases: 2ceb79e0-2ef4-43bc-a763-5500dd887f69
modified: 2025-12-10 11:23:44
---
If I want to run a a file as both a script and import from it then this seems to have been the best approach:
```python
if __name__ == "__main__":
    from dataentry import DataEntry
else:
    from .dataentry import DataEntry
```

^a88390

full code
```python
if __name__ == "__main__":
    from dataentry import DataEntry
else:
    from .dataentry import DataEntry

class SubAndCancellationEntry(DataEntry):

    """

    Represents an entry for subbing and cancellations in the English Castle system.

  

    Attributes:

        id (int): The ID of the entry.

        name (str): The name of the entry.

        staff (str): The staff associated with the entry.

        status (str): The status of the entry.

        level (str): The level of the entry.

        class_code (str): The class code of the entry.

        room (str): The room of the entry.

        time_slot (str): The time slot of the entry.

        cancelled_or_subbed (str): The status of the entry (cancelled or subbed).

        substitute (str): The substitute teacher for the entry.

        date_of_subbing_cancellation (str): The date of subbing or cancellation.

        reason (str): The reason for subbing or cancellation.

        make_up_date (str): The make-up date for the entry.

        subbing_teacher_id (str): The ID of the subbing teacher.

        classification (str): The classification of the entry.

        sub (bool): Indicates if the entry is a sub.

        cancelled (bool): Indicates if the entry is cancelled.

        made_up (bool): Indicates if the entry is made up.

        id_teacher_name_check (str): The ID and teacher name check for the entry.

        submitted_sub_teacher (str): The submitted substitute teacher for the entry.

        valid_sub_teacher_name (str): The valid substitute teacher name for the entry.

        valid_class (str): The valid class for the entry.

    """

  

    def __init__(self, data_dict, mapping='DataEntry/mapping3.json'):

        self.id = None
        self.name = None
        self.staff = None
        self.status = None
        self.level = None
        self.class_code = None
        self.room = None
        self.time_slot = None
        self.cancelled_or_subbed = None
        self.substitute = None
        self.date_of_subbing_cancellation = None
        self.reason = None
        self.make_up_date = None
        self.subbing_teacher_id = None
        self.classification = None
        self.sub = None
        self.cancelled = None
        self.made_up = None
        self.id_teacher_name_check = None
        self.submitted_sub_teacher = None
        self.valid_sub_teacher_name = None
        self.valid_class = None

        super().__init__(mapping_file=mapping, data_dict=data_dict)


def main():

    if __package__ is None or __package__ == '':

        import sys

        from os import path

        sys.path.append( path.dirname( path.dirname( path.abspath(__file__) ) ) )

        from DataProcessing.data import Data

        import os; print(os.getcwd())

    else:

        import os; print(os.getcwd())

        from ..DataProcessing.data import Data

  

    sub_and_cancellation_entries = Data("February - 2024 Online Salary Report EBP Included - S&C Sheet.csv").index_entries_by_key('Teacher ID')

    print(sub_and_cancellation_entries['ECT0SA082'][0])

    SubAndCancellationEntry(sub_and_cancellation_entries['ECT0SA082'][0])

  
  

if __name__ == "__main__":

    main()
```