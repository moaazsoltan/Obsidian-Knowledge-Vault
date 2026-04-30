---
notion-id: 16974275-8ce5-8199-bc4b-e9e7fac4d3e3
modified: 2025-12-19 20:41:02
---
> [!tip] 💡
> Bit Fields provide the ability to pack multiple values into less space than they would normally take.

```c++
// bitfields.cpp by Bill Weinman <http://bw.org/>
// updated 2020-06-24
#include <cstdio>

struct Prefs {
    bool likesMusic : 1; // 1 bit necessary through bool is 1 byte
    bool hasHair : 1;
    bool hasInternet : 1;
    bool hasDinosaur : 1;
    unsigned int numberOfChildren : 4;
};

int main() {
    Prefs homer;
    homer.likesMusic = true;
    homer.hasHair = false;
    homer.hasInternet = true;
    homer.hasDinosaur = false;
    homer.numberOfChildren = 3;
    
    printf("sizeof homer: %zd bits\n", sizeof(homer) * 8);
    printf("sizeof int: %zd bits\n", sizeof(int) * 8);

    if(homer.likesMusic) printf("homer likes music\n");
    if(homer.hasHair) printf("homer has hair\n");
    if(homer.hasInternet) printf("homer has net\n");
    if(homer.hasDinosaur) printf("homer has a dino\n");
    printf("homer has %d children\n", homer.numberOfChildren);
    
    return 0;
}
```