---
notion-id: 16974275-8ce5-8140-b172-de17bbcc6d04
modified: 2025-12-19 20:40:52
---
```c++
// variadic.c by Bill Weinman <http://bw.org/>
// updated 2020-06-24
#include <cstdio>
#include <cstdarg>

// first argument -- int count of remaining args
// remaining args -- doubles for average
// ... variatic argument

double average(const int count, ...)
{
    va_list ap; // va_list is a typedef  OR handle ap:argument pointer
    int i;
    double total = 0.0;
    // start
    va_start(ap, count);
    for(i = 0; i < count; ++i) {
        total += va_arg(ap, double);
    }
    va_end(ap);
		// end
    return total / count;
}

// message works like printf, format plus args
// sends newline after message
int message(const char * fmt, ...) {
    va_list ap;
    va_start(ap, fmt);
    int rc = vfprintf(stdout, fmt, ap);
		// int rc = vfprintf_s(stdout, fmt, ap); more secure for windows (?)
    puts("");
    va_end(ap);
    return rc;
}

int main() {
    message("This is a message");
    message("Average: %lf", average(5, 25.0, 35.7, 50.1, 127.6, 75.0));
    return 0;
}
```