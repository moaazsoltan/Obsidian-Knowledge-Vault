---
aliases: dc39a387-2cf2-4222-ac41-dcc40a8eb895
modified: 2026-02-17 11:15:08
---
- **What it is**: A **binary serialization format** (like JSON/XML but faster and smaller) developed by Google.
- **Purpose**: Efficiently serialize structured data for communication or storage.
- **Key Features**:
    - **Language-agnostic** (define data in `.proto` files, generate code for Python, Go, Java, etc.).
    - **Compact & Fast**: Binary format reduces payload size and speeds up parsing.
    - **Schema-driven**: Enforces strict typing via `.proto` definitions.
#### Example `.proto` file:
```protobuf
syntax = "proto3";

message Person {
  string name = 1;
  int32 id = 2;
  repeated string emails = 3;  // "repeated" = list/array
}
```

Compile to python
```python
protoc --python_out=. person.proto
```