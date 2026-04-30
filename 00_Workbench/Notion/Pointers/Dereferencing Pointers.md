---
notion-id: 16974275-8ce5-8132-8b0d-d3e2e1299d9b
modified: 2025-12-22 10:50:14
---
```c++
#include <iostream>
using namespace std;


int main()
{
	double testScores[5], sum=0;
	double* pTestScores;
	pTestScores = testScores;
	for (int i = 0; i < 5; i++)
	{
		cout << "Enter the test score: " << endl;
		cin >> *(pTestScores + i);
		sum += *(pTestScores + i);
	}
	cout << "testScores: "<<testScores<<endl;
	cout << "Total for all students: " << sum << endl;
	cout << "Average score: " << sum / 5 << endl;

	

    return 0;
}
```