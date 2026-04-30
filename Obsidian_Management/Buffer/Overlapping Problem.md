---
tags:
  - python
  - DSA
aliases: 322fba23-cf88-49cc-83dc-069da8cfb39d
created: 2025-07-16 23:14:01
modified: 2025-07-16 23:14:01
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`

```python
class Rectangle:
    # rect is the attack, and self is teh dragon body
    # def overlaps(self, rect):
    #     if (rect.get_left_x() <= self.get_left_x()) and (rect.get_bottom_y() >= self.get_bottom_y()) and \
    #     (rect.get_right_x() >= self.get_left_x()) and (rect.get_bottom_y() <= self.get_top_y()) :
    #         return True
    #     return False
        

        
    def overlaps(self, rect):
        if (rect.get_left_x() <= self.get_right_x()) and \
        (rect.get_right_x() >= self.get_left_x()) and \
        (rect.get_top_y() >= self.get_bottom_y()) and \
        (rect.get_bottom_y() <= self.get_top_y()):
            return True
        return False


    # don't touch below this line

    def __init__(self, x1, y1, x2, y2):
        self.__x1 = x1
        self.__y1 = y1
        self.__x2 = x2
        self.__y2 = y2

    def get_left_x(self):
        if self.__x1 < self.__x2:
            return self.__x1
        return self.__x2

    def get_right_x(self):
        if self.__x1 > self.__x2:
            return self.__x1
        return self.__x2

    def get_top_y(self):
        if self.__y1 > self.__y2:
            return self.__y1
        return self.__y2

    def get_bottom_y(self):
        if self.__y1 < self.__y2:
            return self.__y1
        return self.__y2

    def __repr__(self):
        return f"Rectangle({self.__x1}, {self.__y1}, {self.__x2}, {self.__y2})"

```