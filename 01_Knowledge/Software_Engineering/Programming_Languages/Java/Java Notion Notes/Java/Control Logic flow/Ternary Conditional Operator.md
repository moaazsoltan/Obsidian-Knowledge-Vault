---
modified: 2026-02-17 11:14:34
---
```C++
\#include <iostream>
int main(void) {
	int x = 5;
	int y = 5;
	std::cout << "Are x and y equal?" << std::endl;
	std::string answer = (x < y && x > y) ? "yes" : "No";
	double z = (x == 6 || y == 5) ? 2.0 : 3.0;
	std::cout << answer << std::endl;
	std::cout << z << std::endl;
}
```