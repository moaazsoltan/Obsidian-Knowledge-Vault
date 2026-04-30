---
notion-id: 16974275-8ce5-81ce-81fa-f27408cf930d
modified: 2025-12-19 20:44:07
---
```c++
#include <iostream>
#include <vector>
#include <algorithm>

int half(int number) {
    return number / 2;
}


int main()
{

    std::vector<int> myTestVector = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 };
    std::vector<int> myTestVector2(myTestVector.size()); 
		// must establish size of array to be transformed to

    std::cout << "My Trasnform Test: \n";
    transform(myTestVector.begin(), myTestVector.end(), myTestVector2.begin(), half);
    for (auto& number : myTestVector2) {
        std::cout << number << std::endl;
    }


    return 0;
}
```