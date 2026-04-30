---
notion-id: 16974275-8ce5-81de-b287-f5acd0b4d29d
modified: 2025-12-19 20:40:50
---
> [!note] 📌
> Partitioning processes the array so that elements that meet the condition come first, while those that don’t come second. stable_partition maintains the order of the sorted elements.
Partitio_copy moves the elements into a separate container

```c++
// partition.cpp by Bill Weinman <http://bw.org/>
// 2018-10-01 for CppSTL
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

template <typename T>
bool is_even_tens(T & n) {
    if(n < 10) return false;
    return ((n / 10) % 2) == 0;
}

template <typename T>
void disp_v(const T & v) {
    if(!v.size()) return;
    for(auto e :  v) { cout << e << " "; }
    cout << endl;
}

int main() {
    // prime numbers > 10 & < 100
    vector<int> v1 = { 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97 };
    vector<int> v2 = { 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97 };

    disp_v(v1);
    
    partition(v1.begin(), v1.end(), is_even_tens<int>);
    disp_v(v1);
    stable_partition(v2.begin(), v2.end(), is_even_tens<int>);
    disp_v(v2);

    // put the partition in a new array
    size_t sz = count_if(v1.begin(), v1.end(), is_even_tens<int>);
    vector<int> v4(sz);
    partition_copy(v1.begin(), v1.end(), v4.begin(), v2.begin(), is_even_tens<int>);


    return 0;
}
```