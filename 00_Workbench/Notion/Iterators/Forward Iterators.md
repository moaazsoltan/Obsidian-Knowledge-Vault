---
notion-id: 16974275-8ce5-81e3-94b2-fe0c496fbf59
modified: 2025-12-22 10:50:14
---
```c++
// forward-iterator.cpp by Bill Weinman <http://bw.org/>
// 2018-09-18 for CppSTL
#include <iostream>
#include <forward_list>
using namespace std;

int main() {
    forward_list<int> fl1 = { 1, 2, 3, 4, 5 };
    forward_list<int>::iterator it1;     // forward iterator, 
		//cannot use a decrement iterator
    
    for(it1 = fl1.begin(); it1!= fl1.end(); ++it1) {
        cout << *it1 << " ";
    }
		
		// the range based for loop uses a forward iteator
		for (int i : fl1) {
		std::cout << i << "  ";			
		}

    cout << endl;
    
    return 0;
}
```