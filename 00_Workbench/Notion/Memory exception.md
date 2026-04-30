---
notion-id: 16974275-8ce5-8120-809e-ff60e6d3ecd7
modified: 2025-12-22 10:50:14
---
```c++
const long int = 102320000000l  
try {
        ip = new long int [count];
    } catch (std::bad_alloc & ba) {
        fprintf(stderr, "Cannot allocate memory (%s)\n", ba.what());
        return 1;
    }

long int *ip;
ip = new(std::nothrow) long int[count]
if (!ip) {
std::cout << "cannot allocate memory" << std::endl;
}
```
