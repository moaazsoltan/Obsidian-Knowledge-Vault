---
notion-id: 16974275-8ce5-8132-820b-e40523194df9
modified: 2025-12-30 19:31:02
---
```c++
// template-variable.cpp by Bill Weinman <http://bw.org/>
// created 2018-09-08
#include <iostream>
using namespace std;

template<typename T>
T pi = T(3.1415926535897932385L);

int main()
{
    cout.precision(20);
    cout << pi<double> << endl;
    return 0;
}
```