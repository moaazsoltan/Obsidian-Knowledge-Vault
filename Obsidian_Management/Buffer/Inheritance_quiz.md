---
tags: 
aliases: 90fc1c8d-3ee8-4cf5-a5ff-cabeb06909fd
created: 2025-07-13 21:38:59
modified: 2025-07-13 21:38:59
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`

# Inheritance Quiz

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/PgYyBq3-1161x500.png)

Example of inheritance in code:

```py
class RealEstate:
    def __init__(self, location):
        self.__location = location


class Residential(RealEstate):
    def __init__(self, location, bedrooms):
        super().__init__(location)
        self.__bedrooms = bedrooms


class House(Residential):
    def __init__(self, location, bedrooms, yard_size):
        super().__init__(location, bedrooms)
        self.__yard_size = yard_size
```