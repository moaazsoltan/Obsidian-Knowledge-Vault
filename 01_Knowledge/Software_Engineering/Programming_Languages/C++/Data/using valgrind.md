---
aliases: c27c624a-1b53-4cd1-90fe-f2f2384cdc6e
modified: 2025-12-15 12:43:30
---
```bash
sudo apt-get update
sudo apt-get install valgrind
g++ -Wall -std=c++20 -g -o q1_a q1_a.cpp -lmpfr -lgmp
valgrind --leak-check=full ./q1_a
```