---
notion-id: 16974275-8ce5-8145-9537-f57c21988592
modified: 2025-12-19 20:42:17
---
```c++
// bidi-iterator.cpp by Bill Weinman <http://bw.org/>
// 2018-09-19 for CppSTL
#include <iostream>
#include <set>
using namespace std;

int main() {
    set<int> set1 = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
    set<int>::iterator it1;   // iterator object

    // iterate forward
    for(it1 = set1.begin(); it1 != set1.end(); ++it1) {
        cout << *it1 << " ";
    }
    cout << endl;

    // iterate backward - decrement before we dereference, not after!
    for(it1 = set1.end(); it1 != set1.begin();) {
        cout << *--it1 << " ";
    }
    cout << endl;
    
    // range-based for loop
    for(int i : set1) {
        cout << i << " ";
    }
    cout << endl;

    return 0;
}
```