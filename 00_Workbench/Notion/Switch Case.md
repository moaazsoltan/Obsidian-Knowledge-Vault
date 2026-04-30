---
notion-id: 16974275-8ce5-81cd-b1c9-e58757ef7ec4
modified: 2025-12-19 20:43:48
---
```c++
#include<bits/stdc++.h>
using namespace std;
 
// Function to convert number into string
string numbers_to_strings(int argument){
    switch(argument) {
        case 0:
            return "zero";
        case 1:
            return "one";
        case 2:
            return "two";
        default:
            return "nothing";
    };
};
 
// Driver program
int main()
{
    int argument = 0;
    cout << numbers_to_strings(argument);
    return 0;
}
```
```c++
// Learning C++ 
// Exercise 04_02
// Switch Statements, by Eduardo Corpeño 

#include <iostream>

using namespace std;

float operand_1, operand_2, result;
char operation;

int main(){
    cout << "Enter Operand 1: " << endl;
    cin >> operand_1;
    cout << "Enter Operand 2: " << endl;
    cin >> operand_2;
    cout << "Choose Operation: + - * /" << endl;
    cin >> operation;

    switch (operation){
    case '+':
        result = operand_1 + operand_2;
        break;
    case '-':
        result = operand_1 - operand_2;
        break;
    case '*':
        result = operand_1 * operand_2;
        break;
    case '/':
        result = operand_1 / operand_2;
        break;
    default:
        result = operand_1 + operand_2;
        break;
    }

    cout << "The result is " << result << endl;
    return (0);
}
```
