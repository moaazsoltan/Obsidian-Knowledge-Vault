---
tags:
aliases: fd657c40-c395-4fe2-ac18-0ca12b936b9f
created: 2025-08-01 02:00:41
modified: 2025-08-01 02:00:41
visit-later: true
parent:
---
# `= this.file.name`
# Pure Functions Practice

Datetimes are infamously a [pain in the neck](https://gist.github.com/timvisee/fcda9bbdff88d45cc9061606b4b923ca) for programming. The least of the list of problems are the order of the year, month and day of a calendar date. Some countries use day-month-year format, others use year-month-day. Some [insane countries](https://iso.mit.edu/americanisms/date-format-in-the-united-states/) use month-day-year because they want everyone else to be miserable.

## Assignment

Fix the `sort_dates` function. It takes as input a list of dates in `"MONTH-DAY-YEAR"` format and returns a list of the dates sorted in ascending order.

## Tips

The built-in [`sorted`](https://docs.python.org/3/library/functions.html#sorted) function might work better here than the `.sort()` list method. Create a function to transform the dates to make them easier to compare with the `sorted` function.

Pay attention to the expected date order. Is it ordered by day, month, or year?

The `sorted` function accepts a second optional parameter. This parameter is a function that will be called on each iteration.

Boots

Spellbook

Community

```python
def sort_dates(dates):
    dates_copy = dates.copy()

    for index, date_copy in enumerate(dates_copy,0):
        month, day, year = date_copy.split("-")
        
        month = "0" + month if len(month) == 1 else month
        day = "0" + day if len(day) == 1 else day
        
        combined_date = year + month + day
        
        date_value = int(combined_date)
        
        dates_copy[index] = (date_copy, date_value)

        
    sorted_dates = sorted(dates_copy, key=lambda x: x[1],reverse=False)
    
    for index, date_copy in enumerate(sorted_dates,0):
        sorted_dates[index] = date_copy[0]
        
    return sorted_dates

date_test = "8-1-2025"
month, day, year = date_test.split("-")
month = "0" + month if len(month) == 1 else month
day = "0" + day if len(day) == 1 else day

combined_date = year + month + day
print(combined_date)
print(int(combined_date))
test_list = ["one", "two", "three"]
for i, tomato in enumerate(test_list,0):
    print(i, tomato)
```

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Coffee Connoisseur, can assist _without penalty_!

- main.py

- main_test.py

Selection deleted

1

2

3

4

5

6

7

8

9

10

11

12

13

14

15

16

17

18

19

20

21

22

23

24

25

26

27

28

29

30

31

32

33

34

35

def sort_dates(dates):

dates_copy = dates.copy()

  

for index, date_copy in enumerate(dates_copy,0):

month, day, year = date_copy.split("-")

month = "0" + month if len(month) == 1 else month

day = "0" + day if len(day) == 1 else day

combined_date = year + month + day

date_value = int(combined_date)

dates_copy[index] = (date_copy, date_value)

  

sorted_dates = sorted(dates_copy, key=lambda x: x[1],reverse=False)

for index, date_copy in enumerate(sorted_dates,0):

sorted_dates[index] = date_copy[0]

return sorted_dates

  

date_test = "8-1-2025"

month, day, year = date_test.split("-")

month = "0" + month if len(month) == 1 else month

day = "0" + day if len(day) == 1 else day

  

combined_date = year + month + day

print(combined_date)

print(int(combined_date))

test_list = ["one", "two", "three"]

for i, tomato in enumerate(test_list,0):

print(i, tomato)

  

Submit

Run

Solution

20250801 20250801 0 one 1 two 2 three --------------------------------- Input: ['07-21-2023', '12-25-2022', '01-01-2023', '01-15-2023', '10-31-2023', '04-10-2023'] Expected: ['12-25-2022', '01-01-2023', '01-15-2023', '04-10-2023', '07-21-2023', '10-31-2023'] Actual: ['12-25-2022', '01-01-2023', '01-15-2023', '04-10-2023', '07-21-2023', '10-31-2023'] Pass --------------------------------- Input: ['08-17-2023', '11-05-2022', '02-28-2023', '06-30-2023', '09-19-2024', '05-22-2023'] Expected: ['11-05-2022', '02-28-2023', '05-22-2023', '06-30-2023', '08-17-2023', '09-19-2024'] Actual: ['11-05-2022', '02-28-2023', '05-22-2023', '06-30-2023', '08-17-2023', '09-19-2024'] Pass --------------------------------- Input: ['07-04-2023', '12-01-2024', '01-20-2023', '03-10-2023', '10-05-2023', '04-25-2023'] Expected: ['01-20-2023', '03-10-2023', '04-25-2023', '07-04-2023', '10-05-2023', '12-01-2024'] Actual: ['01-20-2023', '03-10-2023', '04-25-2023', '07-04-2023', '10-05-2023', '12-01-2024'] Pass --------------------------------- Input: ['08-12-2023', '11-15-2022', '02-10-2023', '06-25-2023', '09-05-2023', '05-05-2023'] Expected: ['11-15-2022', '02-10-2023', '05-05-2023', '06-25-2023', '08-12-2023', '09-05-2023'] Actual: ['11-15-2022', '02-10-2023', '05-05-2023', '06-25-2023', '08-12-2023', '09-05-2023'] Pass --------------------------------- Input: ['07-15-2024', '12-18-2022', '03-30-2023', '03-20-2023', '10-20-2023', '04-05-2023'] Expected: ['12-18-2022', '03-20-2023', '03-30-2023', '04-05-2023', '10-20-2023', '07-15-2024'] Actual: ['12-18-2022', '03-20-2023', '03-30-2023', '04-05-2023', '10-20-2023', '07-15-2024'] Pass --------------------------------- Input: ['08-22-2023', '11-30-2022', '02-05-2023', '06-10-2023', '09-25-2023', '05-10-2023'] Expected: ['11-30-2022', '02-05-2023', '05-10-2023', '06-10-2023', '08-22-2023', '09-25-2023'] Actual: ['11-30-2022', '02-05-2023', '05-10-2023', '06-10-2023', '08-22-2023', '09-25-2023'] Pass --------------------------------- Input: ['07-10-2024', '12-10-2022', '01-25-2023', '03-05-2023', '10-15-2023', '04-15-2023'] Expected: ['12-10-2022', '01-25-2023', '03-05-2023', '04-15-2023', '10-15-2023', '07-10-2024'] Actual: ['12-10-2022', '01-25-2023', '03-05-2023', '04-15-2023', '10-15-2023', '07-10-2024'] Pass --------------------------------- Input: ['08-02-2023', '11-25-2022', '02-15-2024', '06-05-2023', '09-10-2023', '05-01-2023'] Expected: ['11-25-2022', '05-01-2023', '06-05-2023', '08-02-2023', '09-10-2023', '02-15-2024'] Actual: ['11-25-2022', '05-01-2023', '06-05-2023', '08-02-2023', '09-10-2023', '02-15-2024'] Pass ============= PASS ============== 8 passed, 0 failed