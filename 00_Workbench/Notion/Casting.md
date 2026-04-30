---
notion-id: 16974275-8ce5-81a1-a485-f01387106aca
modified: 2025-12-19 20:41:15
---
```c++
#include <iostream>
using namespace std;

float flt = -7.44f;
int32_t sgn;
uint32_t unsgn;

int main(int argc, char const *argv[])
{

    // Implicit
    sgn = flt; // implicit time convertion or cast. This value gets truncated.
    unsgn = sgn; // if an unsigned is asssigned a signed integer the complement becomes the result
    // 2^32 - 7
    cout << " float:" << flt << endl;
    cout << " int32:" << sgn << endl;
    cout << "unit32:" << unsgn << endl;

    // Explicit casting

    int Fahrenheit = 100;
    int celsius;
    celsius = ((float)5/9.0) * (Fahrenheit - 32);
    // 5/9 is rounded up to the quotient which is 0 in this case.

    cout << Fahrenheit << endl;
    cout << celsius << endl;

    float weight = 10.99;
    cout << endl;
    cout << "Float           :" << weight << endl;
    cout << "Integer part    :" << (int)weight << endl;
    cout << "Fractional part :" << (int)((weight - (int)weight) * 10000) << endl;
    // Approximations with a small error when using floats, limitation 
    // of floating point number representation. Better approximation
    // with doubles


    return(0);

}
```