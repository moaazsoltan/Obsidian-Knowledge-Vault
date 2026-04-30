---
tags:
  - csharp/index
aliases:
  - Glossary
  - C# Terms
created: 2026-04-30
modified: 2026-04-30 17:38:09
---

# C# Glossary

[[CSharp_Home|← C# Home]]

Small, practical definitions for terms that appear across the notes.

---

## Core Language

| Term | Definition |
|---|---|
| **CLR** | Common Language Runtime — the runtime that executes .NET code. |
| **Assembly** | Compiled `.dll` or `.exe` output from a .NET project. |
| **Namespace** | Logical grouping for types — prevents name collisions. |
| **Class** | Reference type used to model objects with state and behaviour. |
| **Struct** | Value type — copied by value, no heap allocation. |
| **Record** | Type designed for data modelling with value-equality semantics. |
| **Interface** | Contract describing members a type must implement. |
| **Generic** | Type or method parameterised by another type, e.g. `List<T>`. |
| **Nullable** | A value type that can also hold `null`: `int?`, `string?`. |
| **Expression-bodied** | Single-line method or property using `=>` syntax. |

---

## Common .NET Terms

| Term | Definition |
|---|---|
| **NuGet** | .NET package manager — equivalent to pip, npm, cargo. |
| **Dependency Injection** | Providing dependencies from outside rather than constructing them internally. |
| **Transient** | New DI instance every time it is requested. |
| **Scoped** | One DI instance per scope (commonly one web request). |
| **Singleton** | One DI instance for the application lifetime. |
| **Middleware** | ASP.NET Core pipeline component that inspects or modifies requests/responses. |
| **DTO** | Data Transfer Object — a simple shape for moving data across boundaries. |
| **BCL** | Base Class Library — the standard library shipped with .NET. |

---

## Delegates & Events

| Term | Definition |
|---|---|
| **Delegate** | Typed reference to a method — a function pointer with a signature. |
| **Event** | Delegate-backed notification where only the declaring type can raise it. |
| **Multicast delegate** | A delegate holding more than one method — all called on invoke. |
| **Observer pattern** | Publish/subscribe design where a subject notifies observers when something changes. |
| **INotifyPropertyChanged** | Interface for notifying UI or data-binding layers of property changes. |

---

## Memory & Performance

| Term | Definition |
|---|---|
| **Stack** | Fast, automatic memory for value types and method frames. |
| **Heap** | GC-managed memory for reference type objects. |
| **Boxing** | Wrapping a value type in an `object` — causes a heap allocation. |
| **GC** | Garbage Collector — automatically frees heap objects with no references. |
| **IDisposable** | Interface for deterministic cleanup of unmanaged resources. |
| **Span\<T\>** | Stack-allocated, zero-copy slice of memory. |

---

## Async & Concurrency

| Term | Definition |
|---|---|
| **Task** | Representation of asynchronous work. |
| **async / await** | C# syntax for non-blocking asynchronous code. |
| **Concurrency** | Handling multiple tasks in overlapping time periods. |
| **Parallelism** | Executing multiple tasks simultaneously on multiple cores. |
| **Race condition** | Bug caused by non-deterministic ordering of operations across threads. |
| **Deadlock** | Two threads each waiting for a resource the other holds — both stall. |
| **CancellationToken** | Cooperative mechanism to signal cancellation to async operations. |

---

## Related Notes

- [[CSharp_Home|C# Home — all sections]]
- [[CSharp_Roadmap|Learning Path]]
