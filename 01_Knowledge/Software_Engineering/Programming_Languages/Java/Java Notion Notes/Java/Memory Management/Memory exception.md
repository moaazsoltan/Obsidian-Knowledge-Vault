---
modified: 2025-12-06 20:02:47
---
```C++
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