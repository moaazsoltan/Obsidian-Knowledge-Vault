---
notion-id: 16974275-8ce5-8143-b649-d5dec64d6800
modified: 2025-12-22 10:50:14
---
> [!tip] 💡
> This can be used to sort / manipulate the addresses of data instead of the entire data.

```c++
using namespace std;


int main()
{
	int num = 10;
	int* pNum = &num;
	int** p2Num = &pNum;

    return 0;
}
```
## DXPower’s explanation as to why to use pointers to pointers