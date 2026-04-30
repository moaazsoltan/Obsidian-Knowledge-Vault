---
aliases: 5db46c06-1e67-4582-be35-9e3ecffa0213
modified: 2025-12-10 11:23:44
---

| Name         | `=this.file.name`     |
| ------------ | --------------------- |
| **Created**  | `=this.file.ctime`    |
| **Modified** | `=this.file.mtime`    |
| **Parent**   | `=this.file.inlinks`  |
| **Children** | `=this.file.outlinks` |

```python
import json

global MAPPING_FILE

MAPPING_FILE = "Teacher/mapping.json"

  

class PartTimeTeacherSalaryReportEntry:

    MAPPING_FILE = MAPPING_FILE

    def __init__(self):

        self._json_file = "Teacher/mapping.json"

        self.teacher_id = None

        self.teacher_name = None

        self.employment = None

        self.ge_rate = None

        self.ebp_rate = None

        self.ac_rate = None

        self.t1_cls = None

        self.t1_m = None

        self.t1_a = None

        self.t1_e = None

        self.t1_m_class = None

        self.t1_a_class = None

        self.t1_e_class = None

        self.t1_m_catg = None

        self.t1_a_cat = None

        self.t1_e_cat = None

        self.t1_ge = None

        self.t1_sk = None

        self.t1_ac = None

        self.t1_1ka = None

        self.t1_ebp = None

        self.t2_cls = None

        self.t2_m = None

        self.t2_a = None

        self.t2_e = None

        self.t2_m_class = None

        self.t2_a_class = None

        self.t2_e_class = None

        self.t2_m_catg = None

        self.t2_a_cat = None

        self.t2_e_cat = None

        self.t2_ge = None

        self.t2_sk = None

        self.t2_ac = None

        self.t2_ka = None

        self.t2_ebp = None

        self.ge_hrs = None

        self.sk_hrs = None

        self.ac_hrs = None

        self.ebp_hrs = None

        self.ge_hrs_mod = None

        self.sk_hrs_mod = None

        self.ac_hrs_mod = None

        self.ebp_hrs_mod = None

        self.ge_subs = None

        self.sk_subs = None

        self.ac_subs = None

        self.ka_subs = None

        self.ebp_subs = None

        self.ge_subbed = None

        self.sk_subbed = None

        self.ac_subbed = None

        self.ka_subbed = None

        self.ebp_subbed = None

        self.ge_c_wo_mu = None

        self.sk_c_wo_mu = None

        self.ac_c_wo_mu = None

        self.ka_c_wo_mu = None

        self.ebp_c_wo_mu = None

        self.t1_sk_b = None

        self.t1_ac_b = None

        self.t2_sk_b = None

        self.t2_ac_b = None

        self.ttl_ge_hrs = None

        self.ttl_sk_hrs = None

        self.ttl_ac_hrs = None

        self.ttl_ebp_hrs = None

        self.ge_pay = None

        self.sk_pay = None

        self.ac_pay = None

        self.ebp_pay = None

        self.modifications = None

        self.total_pay = None

        self.final_pay = None

        self.currency = None

        self.email = None

  

    @staticmethod

    def construct_from_json_and_dict(data_dict):

        # Create a new instance of the Teacher class with default values

        teacher_instance = PartTimeTeacherSalaryReportEntry()

  

        # Load the mapping from the JSON file

        with open(MAPPING_FILE , 'r') as f:

            mapping = json.load(f)

  

        # Create a new dictionary with the keys mapped to the class attributes

        new_dict = {}

        for key, value in mapping.items():

            if value not in data_dict:

                raise KeyError(f"Key '{value}' from mapping not found in data_dict")

            new_dict[key] = data_dict[value]

  

        # Update the class instance with the new dictionary

        for key, value in new_dict.items():

            if hasattr(teacher_instance, key):

                setattr(teacher_instance, key, value)

  

        return teacher_instance

  
  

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

  

    teachers = Data("Input/Monthly Salary Report/February - 2024 Online Salary Report EBP Included - Downloadable Report.csv").get_data()

    print(teachers[0])

  

    # Create a new dataclass instance

    teacher_instance = PartTimeTeacherSalaryReportEntry.construct_from_json_and_dict(teachers[0])

    print(teacher_instance.teacher_name)

    print(teacher_instance.email)

  

if __name__ == "__main__":

    main()
```
