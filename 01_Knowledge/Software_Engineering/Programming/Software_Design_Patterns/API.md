---
aliases: 0fc47b95-5343-465c-8fbb-0ef50f98a2b9
modified: 2026-02-17 11:15:27
---
[[01_Knowledge/Software_Engineering/Programming/Software_Design_Patterns/API_Design_Patterns/RESTful]]
[[01_Knowledge/Software_Engineering/Programming/Software_Design_Patterns/API_Design_Patterns/protobuf]]
[[01_Knowledge/Software_Engineering/Programming/Software_Design_Patterns/API_Design_Patterns/gRPC]]


---

### **FastAPI vs. gRPC**
| Feature       | FastAPI (REST/HTTP) | gRPC |
|--------------|--------------------|------|
| **Protocol** | HTTP/1.1 (JSON)    | HTTP/2 (binary) |
| **Speed**    | Slower (text-based)| Faster (binary) |
| **Use Case** | External APIs, browsers | Internal services, low-latency systems |
| **Streaming** | Limited (e.g., SSE) | Full support (bidirectional) |

---

### **When to Use What?**
- **FastAPI**:
  - Public-facing APIs (browser/third-party friendly).
  - When you need Swagger docs or JSON compatibility.
- **gRPC + protobuf**:
  - Internal microservices (e.g., Kubernetes clusters).
  - High-performance requirements (e.g., financial systems, IoT).

---

### **Combining Both**
You can even use **FastAPI and gRPC together**! For example:
- Expose a **REST API** via FastAPI for external clients.
- Use **gRPC** internally between backend services.

Both are powerful tools in modern backend development. 🚀
