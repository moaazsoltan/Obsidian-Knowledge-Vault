---
notion-id: 16974275-8ce5-814e-a395-f53a3cbcf6f9
modified: 2025-12-19 20:43:56
---
```c++
#include <iostream>
#include <string>
#include <vector>


template <typename T>
T maxof ( const T & a, const T & b ) {
    return ( a > b ? a : b );
}

template <typename T>
void print_vector(const std::vector<T> & arg_vector) {
    if (arg_vector.empty())
        return;
    for (const T& elem : arg_vector) {
        std::cout << elem;
    }
}

int main() {
    int a = 7;
    int b = 9;
    
    std::cout << "max is " << maxof<int>( a, b ) << std::endl;
    
    std::vector<std::string> testVector = { "hello!", "This is ", "a "," test vector!" };
    print_vector(testVector);
    return 0;
}
```