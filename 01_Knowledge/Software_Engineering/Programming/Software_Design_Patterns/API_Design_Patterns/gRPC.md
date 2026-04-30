---
aliases: a07c0e8c-e318-449c-8672-3874ffd53da4
modified: 2026-02-17 11:15:19
---
# gRPC
- **What it is**: A **high-performance RPC (Remote Procedure Call) framework** built on top of protobuf.
- **Purpose**: Enable efficient service-to-service communication (e.g., microservices).
- **Key Features**:
  - Uses **HTTP/2** (multiplexed, low-latency).
  - Supports **4 communication patterns**:
    1. Unary (single request → single response).
    2. Server streaming (single request → stream of responses).
    3. Client streaming (stream of requests → single response).
    4. Bidirectional streaming.
  - **Code generation** from `.proto` files (like protobuf but adds RPC methods).

#### Example `.proto` with gRPC:
```protobuf
service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest { string name = 1; }
message HelloReply { string message = 1; }
```
- Generate Python gRPC code:  
  ```sh
  python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. greeter.proto
  ```
  Produces `greeter_pb2.py` (messages) and `greeter_pb2_grpc.py` (services).