---
notion-id: 16974275-8ce5-810e-a0c7-eacbf05d2e17
modified: 2025-12-30 19:31:31
---
```c++
int main() {
    std::vector<int> x = { 1, 2, 3 };
    std::vector<int> y = { 4, 5 };

    // 1. Copy constructor + std::move + std::back_inserter

//    std::vector<int> v(x);
//    std::move(y.begin(), y.end(), std::back_inserter(v));
    std::move(x.begin(), x.end(), std::back_inserter(y));
//    printContainer(v);
    printContainer(x);
    printContainer(y);
//    v.clear();  // clear the vector
}
```
[https://www.techiedelight.com/concatenate-two-vectors-cpp/#:~:text=The%20simplest%20solution%20is%20to,vectors%20into%20the%20destination%20vector](https://www.techiedelight.com/concatenate-two-vectors-cpp/#:~:text=The%20simplest%20solution%20is%20to,vectors%20into%20the%20destination%20vector)