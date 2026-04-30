---
notion-id: 16974275-8ce5-8122-b2d0-df80ad7354f6
modified: 2026-02-09 14:21:12
---
```c++
#include <iostream>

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
```c++
s_Speed = sLevel > 5 ? s_Level > 10 ? 15 : 10 : 5
```
![[Obsidian_Management/attachments/Untitled 28.png]]