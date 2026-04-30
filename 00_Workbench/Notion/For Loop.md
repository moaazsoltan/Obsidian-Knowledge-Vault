---
notion-id: 16974275-8ce5-8121-b259-d321b2ce6cd6
modified: 2025-12-22 10:33:02
---
```c++
// NUll counts as false or string terminator
int i;
for (i = 0, string[i], i++)
;
std::cout << i << std::endl;
```
```c++
// Learning C++ 
// Exercise 04_04
// For Loops, by Eduardo Corpeño 

#include <iostream>
#include <vector>

using namespace std;

vector<int> numbers = {12,25,31,47,58};
float average;

int main(){
    average = 0.0f;
    for (int i = 0; i < numbers.size(); i++)
        average += numbers[i];
    average /= numbers.size();
    cout << "Average: " << average << endl;

    average = 0.0f;
		// range based for loops, traversing a specified range with an iterator
		// x becomes a copy of the iterated item, not a reerence to it.
    for (auto x : numbers)
        average += x;
    average /= numbers.size();
    cout << "Average: " << average << endl;
   
    return (0);
}
```
