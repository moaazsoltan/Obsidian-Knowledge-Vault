---
notion-id: 16974275-8ce5-81e1-82e1-ed45d1a60c7a
modified: 2025-12-19 20:40:48
---
```c++
// replace.cpp by Bill Weinman <http://bw.org/>
// 2018-09-30 for CppSTL
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

template <typename T>
bool is_even(const T & n) {
    return ((n % 2) == 0);
}

template <typename T>
void disp_v(const T & v) {
    if(!v.size()) return;
    for(auto e :  v) { cout << e << " "; }
    cout << endl;
}

int main() {
    // prime numbers < 100
    vector<int> v1 = { 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97 };
    disp_v(v1);

    replace(v1.begin(), v1.end(), 47, 99);
    disp_v(v1);

    return 0;
}
```
### remove on same code
```c++
int main() {
    // prime numbers < 100
    vector<int> v1 = { 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97 };
    disp_v(v1);

    auto it = remove(v1.begin(), v1.end(),99);
    if (it == v1.end()) {
        cout << "No elements were removed" << endl;
    }
    else {
        v1.resize(it - v1.begin());
    }
    disp_v(v1);

    return 0;
}
```
### Unique, remove consecutive duplicates
```c++
auto it = unique(v1.begin(), v1.end();
```