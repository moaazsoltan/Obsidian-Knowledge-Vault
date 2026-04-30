---
notion-id: 16974275-8ce5-81e1-9cac-f5f83ba59d56
modified: 2025-12-22 10:50:14
---
```c++
// output-iterator.cpp by Bill Weinman <http://bw.org/>
// 2018-09-18 for CppSTL
#include <iostream>
#include <iterator>
using namespace std;

int main()
{
    ostream_iterator<int> output(cout, " ");
    
    for(int i : { 3, 197, 42 }) {
        *output++ = i;
    }
    cout << endl;

    return 0;
}
```