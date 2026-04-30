---
notion-id: 16974275-8ce5-81e7-a566-da9bd545aa6f
modified: 2025-12-22 10:50:14
---
```c++
#include "stdafx.h"
#include <iostream>
using namespace std;

int main()
{
	double values[10];						//declare an array values with 10 elements
	double* pValue = values;				//define a pointer to the array
	cout << "value array address: "<< values << endl;	
	cout << "pValues: " << pValue << endl;

    return 0;
}
```
> [!tip] 💡
> An array points at the address which is at the start of the array. Addresses in array increment by the value of the size of the data type that it contains