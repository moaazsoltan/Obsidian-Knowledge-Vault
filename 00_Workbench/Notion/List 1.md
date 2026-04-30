---
notion-id: 16974275-8ce5-81f5-bff0-cbc25f34a36e
modified: 2025-12-19 20:42:20
---
```c
#include <iostream>
#include <list>
int main() {
    // Create a list and initialize it with 5 elements of value 119
    std::list<int> listOfInts(5, 119);
    // Iterate over the list and display numbers
    for (int val : listOfInts)
        std::cout << val << ",";
    std::cout << std::endl;
    return 0;
}
```
```c++
#include <iostream> 
using namespace std;

int main() {
    int ages[10] = {2};


    for(const int &age : ages)
        cout << "value of text: " << age << endl;
}
```