---
tags:
  - csharp/async
  - moc
modified: 2026-04-30 17:38:09
---

# Concurrency — Map of Content

[[../00_Index/CSharp_Home|← C# Home]]

## Notes in this section

- [[Multithreading|Multithreading]]
- [[Async_Await|Async & Await]]
- [[Cancellation_Tokens|Cancellation Tokens]]
- [[Producer_Consumer|Producer–Consumer Pattern]]

## Mental Model at a Glance

```
Thread.Join  →  BLOCKS the calling thread (waiter stands at kitchen window)
await        →  RELEASES the calling thread (waiter serves other tables)
```

- **Threads** → CPU-heavy parallel work
- **async/await** → I/O-bound waiting (files, network, DB)
