---
notion-id: 16974275-8ce5-81df-b652-cc573ef7a24d
modified: 2025-12-19 20:44:12
---
In the C++ 11 standard, the language got a very nice addition called type inference. It's a convenient way of creating a variable with the type that suits the value you want to assign to it. **The only catch is that you must initialize the variable **
at declaration.
```c++
#include <iostream>
#include <typeinfo>


using namespace std;
auto a = 8;
auto b = -123;
auto c = 'i';
auto d = 3.14f;
auto e = 3.14;
auto f = false;

int main(int argc, char const *argv[])
{
    /* code */

    cout << typeid(a).name() << endl;
    cout << typeid(b).name() << endl;
    cout << typeid(c).name() << endl;
    cout << typeid(d).name() << endl;
    cout << typeid(e).name() << endl;
    cout << typeid(f).name() << endl;
    return 0;
}
```
> [!tip] 💡
> Allows to find the type of data

```c++
#include <cstdio>
#include <typeinfo>

struct A { int x; };
struct B { int x; };

A a1;
A a2;
B b1;
B b2;

int main() {
    if(typeid(a1) == typeid(A)) {
        puts("same");
    } else {
        puts("different");
    }
    return 0;
}
```