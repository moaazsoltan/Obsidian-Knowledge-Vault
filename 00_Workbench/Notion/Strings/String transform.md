---
notion-id: 16974275-8ce5-81ab-aa7e-cee3c54bb431
modified: 2026-02-09 20:56:48
---
```c++
#include <iostream>
#include <string>
#include <algorithm>
#include <locale>
using namespace std;

int main()
{
    string s1 = "this is a string";
    cout << s1 << endl;
    
    string s2(s1.size(), '.');
    transform(s1.begin(), s1.end(), s2.begin(), ::toupper);
    
    cout << s2 << endl;

    return 0;
}
```
> [!tip] 💡
> 
> 1. well you explicitly requested the one that wasn't, but since this specific one comes from the c standard library there are some shenanigans here
> 2. *** 2022-08-20T12:22:00.000+03:00 ***** 2022-08-20T12:22:00.000+03:00 ***** 2022-08-20T12:22:00.000+03:00 ***
> `#include <ctype.h>` is the c compatibility header, which is useful to compile source files that are meant to compile with either c or c++
> 3. *** 2022-08-20T12:22:00.000+03:00 ***** 2022-08-20T12:22:00.000+03:00 ***** 2022-08-20T12:22:00.000+03:00 ***
> it exposes function names/symbols as they would be available in c
> 4. *** 2022-08-20T12:23:00.000+03:00 ***** 2022-08-20T12:23:00.000+03:00 ***** 2022-08-20T12:23:00.000+03:00 ***
> in particular you get access to a function `toupper` in the global namespace, since c doesn't have any concept of namespace
> 5. `#include <cctype>` is the c++ version of that header, which is better to use in a c++ environment that doesn't need that compatibility
> 6. *** 2022-08-20T12:24:00.000+03:00 ***** 2022-08-20T12:24:00.000+03:00 ***** 2022-08-20T12:24:00.000+03:00 ***
> here you're using `iostream` so your code has no chance to ever compile as c code, so there's no point using `ctype.h` over `cctype`
> 7. *** 2022-08-20T12:24:00.000+03:00 ***** 2022-08-20T12:24:00.000+03:00 ***** 2022-08-20T12:24:00.000+03:00 ***
> `cctype` only guarantees that you'll have access to `std::toupper`
> 8. *** 2022-08-20T12:24:00.000+03:00 ***** 2022-08-20T12:24:00.000+03:00 ***** 2022-08-20T12:24:00.000+03:00 ***
> which does the same stuff as `::toupper`
> 9. *** 2022-08-20T12:24:00.000+03:00 ***** 2022-08-20T12:24:00.000+03:00 ***** 2022-08-20T12:24:00.000+03:00 ***
> but is part of the appropriate namespace
> 10. *** 2022-08-20T12:25:00.000+03:00 ***** 2022-08-20T12:25:00.000+03:00 ***** 2022-08-20T12:25:00.000+03:00 ***
> it is implementation defined whether a c++ compiler/implementation in which you have `#include <ctype.h>` will allow you to use `std::toupper`
> it is implementation defined whether a c++ compiler/implementation in which you have `#include <cctype>` will allow you to use `::toupper`
> 