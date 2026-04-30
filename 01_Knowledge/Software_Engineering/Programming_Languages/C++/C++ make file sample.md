---
aliases: 55c7d7ba-ed69-4276-b986-fdef78df5091
modified: 2026-02-17 11:15:01
---

> [!NOTE] Executation
> `make file`

```
# Makefile

# Compiler

CXX = g++

# Compiler flags

CXXFLAGS = -Wall -std=c++20 -IHeaders

# Target executable name

TARGET = $@
  
# Source file

SRC = $<
  
%: %.cpp

    $(CXX) $(CXXFLAGS) -o $(TARGET) $(SRC)
  
clean:
    -rm -f $(TARGET)
```

```
# Compiler

CXX = g++

  

# Compiler flags

CXXFLAGS = -Wall -std=c++20 -IHeaders

  

# Linker flags

LDFLAGS = -lmpfr -lgmpxx -lgmp

  

# Pattern rule for building the target

%: %.cpp

    $(CXX) $(CXXFLAGS) -o $@ $< $(LDFLAGS)

  

# Clean target

clean:

    rm -f $(TARGET) *.o
```