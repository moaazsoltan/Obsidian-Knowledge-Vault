---
notion-id: 16974275-8ce5-81b7-9fff-ce3139ae3434
modified: 2025-12-19 20:42:07
---
```c++
// Learning C++ 
// Exercise 04_01
// If Statements, by Eduardo Corpeño 

#include <iostream>

using namespace std;

int a = 1023;
bool flag = false;
char letter = 'd';

int main(){
		// if only 1 lince after if statements, no need for curly brackets
    if (a > 1000)
        cout << "Warning: a is over 1000." << endl;

    if (a % 2)
        cout << "a is odd" << endl;
    else
        cout << "a is even" << endl;

    cout << "The letter " << letter << " is ";
    if (letter != 'a' && letter != 'e' && letter != 'i' && letter != 'o' && letter != 'u' &&
        letter != 'A' && letter != 'E' && letter != 'I' && letter != 'O' && letter != 'U')
        cout << "not ";
    cout << "a vowel." << endl;

    if (flag)
        cout << "The flag is true!" << endl;

    return (0);
}
```

