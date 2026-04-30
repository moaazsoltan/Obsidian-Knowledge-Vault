---
notion-id: 16974275-8ce5-8149-ab57-c500a953ff20
modified: 2025-12-19 20:43:05
---
```c++
// this makes a copy of the iterated object
for (auto x : my_vector) {
		cout << "x" << end;
}

// this references the iterated object
for (auto& x : my_vector) {
		cout << "x" << end;
}

	// range based for loops, traversing a specified range with an iterator
	// x becomes a copy of the iterated item, not a reference to it.
  for (auto x : numbers)
      average += x;
  average /= numbers.size();
  cout << "Average: " << average << endl;
 
  return (0);
```
```c++
// Starting the range based for loop from a specific index
#include <iostream>
#include <list>
#include <ranges>

int main()
{
    std::list<int> lis1 = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

    int i = 1;
    for (int& x : lis1 | std::views::drop(5))
    {
        std::cout << x << std::endl;
    }
}
```
## One liner range based loop!