---
notion-id: 16974275-8ce5-813b-9922-d4d95560f82e
modified: 2025-12-19 20:43:47
---
```c++
int main(){
    const int  MAX_AGE = 90;
    int* a = new int;
    *a = 2;
    a = (int*) &MAX_AGE;
    std::cout << MAX_AGE << std::endl;
    std::cout << *a << std::endl;
};
```