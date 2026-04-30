---
notion-id: 16974275-8ce5-81d0-b128-f5a256a2599f
modified: 2025-12-19 20:40:49
---
```c++
// modify.cpp by Bill Weinman <http://bw.org/>
// 2018-11-06 for CppSTL
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

template <typename T>
void disp_v(const T & v) {
    if(!v.size()) return;
    for(auto e :  v) { cout << e << " "; }
    cout << endl;
}

int main() {
    // prime numbers < 100
    vector<int> v1 = { 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97 };
    vector<int> v2(v1.size(), 0);
    disp_v(v1);
    disp_v(v2);
		// copy_n (number of items to copy)
		// ccopy_backward: copies elements back to front, but result original order
		// reverse _copy
		// revrese
		// fill
		// fill_n
		// 
		// generate: generates values from a functoin to fill a container 
		// random_shuffle -> deprecated
		// shuffle, requires seed
    copy(v1.begin(), v1.end(), v2.begin());
    disp_v(v2);

    return 0;
}
```
```c++
// randomize.cpp by Bill Weinman <http://bw.org/>
// 2018-11-06 for CppSTL
#include <iostream>
#include <algorithm>
#include <random>
#include <vector>
using namespace std;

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
    
    random_device rd;
    mt19937 g(rd());
    
    shuffle(v1.begin(), v1.end(), g);
    disp_v(v1);
    
    return 0;
}
```