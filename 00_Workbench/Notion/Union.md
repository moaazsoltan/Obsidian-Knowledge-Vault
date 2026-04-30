---
notion-id: 16974275-8ce5-81b6-a985-d77aac5af15a
modified: 2025-12-19 20:44:15
---
> [!tip] 💡
> A union is a data structure that allows you to use the same memory space for different types.

```c++
// union.cpp by Bill Weinman <http://bw.org/>
// updated 2020-06-24
#include <cstdio>
#include <cstdint>

union ipv4 {
    uint32_t i32;
    struct {
        uint8_t a; // octents as its probulated of 8 bits
        uint8_t b;
        uint8_t c;
        uint8_t d;
    } octets;
};

int main()
{
    union ipv4 addr;
    addr.octets = { 192, 168, 73, 42 };
    printf("addr is %d.%d.%d.%d is %08x\n",
           addr.octets.a, addr.octets.b, addr.octets.c, addr.octets.d, addr.i32 );
    return 0;
}
```