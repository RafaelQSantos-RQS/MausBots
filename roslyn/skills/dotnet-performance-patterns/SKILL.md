---
name: dotnet-performance-patterns
description: ">-"
---

# .NET Performance Patterns & Allocation Audit

Engineering guide for analyzing C# and .NET code for performance anti-patterns, eliminating unnecessary garbage collector (GC) allocations, and optimizing execution on critical hot paths.

---

## Agentic RAG — Reference Navigation Matrix

When diagnosing hot paths or optimizing CPU and memory performance, consult the offline reference manuals in [references/](./references/):

| Area of Concern | Reference Document | Key Topics Covered |
|---|---|---|
| **Memory & Zero-Allocation** | [Memory, Spans & Allocations](./references/memory-spans-and-allocations.md) | `Span<T>`, `ReadOnlySpan<T>`, `stackalloc`, `ArrayPool<T>`, `MemoryPool<T>`, eliminating boxing and closure allocations. |
| **Collections & LINQ on Hot Paths** | [Collections & LINQ Hot Paths](./references/collections-and-linq-hotpaths.md) | Pre-sizing collections (`capacity`), avoiding LINQ allocations in loops, `FrozenDictionary<K, V>`, `FrozenSet<T>`, struct enumerators. |
| **String & Regex Efficiency** | [Regex & String Optimizations](./references/regex-and-string-optimizations.md) | `[GeneratedRegex]` source generators, `string.Create`, zero-alloc parsing with `Utf8Parser`, avoiding `string.Split()` and `+` concatenation. |
| **I/O & Serialization** | [Serialization & I/O Efficiency](./references/serialization-and-io-efficiency.md) | `System.Text.Json` source generation (`JsonSerializerContext`), stream piping with `PipeReader` / `PipeWriter`, pooled HTTP handlers. |

---

## 1. Quick Severity & Prioritization Rules

| Severity | Signal / Anti-Pattern | Required Fix |
|---|---|---|
| 🔴 **Critical** | Thread pool starvation, synchronous blocking (`.Result`), regex catastrophic backtracking | Await asynchronously, use `[GeneratedRegex]` with timeouts |
| 🟡 **High** | Allocating memory inside tight loops ($O(N)$ allocations), un-sized collections resizing | Pre-size collections, use `ArrayPool<T>.Shared` or `Span<T>` |
| 🟡 **High** | Calling `.Substring()`, `string.Split()` repeatedly in hot parsers | Replace with `ReadOnlySpan<char>` slicing |
| ℹ️ **Medium** | Re-evaluating read-only dictionary lookups on static data | Convert to `FrozenDictionary` or `FrozenSet` (.NET 8+) |
| ℹ️ **Medium** | Standard JSON reflection serialization in microservices | Switch to `JsonSerializerContext` source generator |

---

## 2. Decision Guide: Slicing and Buffers

```mermaid
flowchart TD
    Data[Need to slice / process buffer?] --> Async{"In an async method across awaits?"}
    Async -- Yes --> Mem["Use Memory&lt;T&gt; or ReadOnlyMemory&lt;T&gt;"]
    Async -- No --> Size{"Buffer size known and small (&lt; 1KB)?"}
    Size -- Yes --> Stack["stackalloc with Span&lt;T&gt;"]
    Size -- No --> Large{"Large or dynamic size?"}
    Large -- Yes --> Pool["ArrayPool&lt;T&gt;.Shared.Rent()"]
    Large -- No --> View["Slice existing string/array with ReadOnlySpan&lt;T&gt;"]
```
