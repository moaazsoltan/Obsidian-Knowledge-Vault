---
notion-id: 16974275-8ce5-81bd-8be9-cbe0d415c799
modified: 2025-12-30 19:31:31
---
```c++
// Learning C++ 
// Exercise 04_03
// While Loops, by Eduardo Corpeño 

#include <iostream>
#include <vector>

using namespace std;

vector<int> numbers = {12,25,31,47,58};

int main(){
    auto ptr = numbers.begin();
    
    while (ptr != numbers.end()){
        cout << *ptr << " ";
        ptr = next(ptr, 1);
    }
    cout << endl;

    int i = 0;
    do{
        cout << numbers[i] << " ";
        i++;
    } while (i < numbers.size());
    cout << endl;

    return (0);
}
```