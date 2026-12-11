---
name: modern-csharp
description: ">-"
---

# Modern C# (C# 12, 13 & 14 / .NET 8, 9 & 10+)

Comprehensive guide for writing concise, safe, and high-performance modern C#. Focuses on idiomatic language features introduced across C# 12, C# 13, and C# 14 (.NET 8, 9, and 10+).

---

## Agentic RAG — Reference Navigation Matrix

When solving specific architectural problems, consult the offline reference manuals in [references/](./references/):

| Area of Concern | Reference Document | Key Topics Covered |
|---|---|---|
| **Language Features & Evolution** | [C# 12-14 Features](./references/csharp-12-14-features.md) | Primary constructors, collection expressions `[]`, `field` keyword, extension members, ref struct interfaces, `params Collections`. |
| **Data Modeling & Immutability** | [Records & Structs Decision Matrix](./references/records-and-structs-decision-matrix.md) | `record class` vs `readonly record struct` vs `class`, `required` properties, `init`-only setters, value equality. |
| **Pattern Matching Recipes** | [Pattern Matching Cookbook](./references/pattern-matching-cookbook.md) | Switch expressions, property patterns, positional patterns, list patterns, guard clauses (`when`), null and type discrimination. |

---

## 1. Core Idioms & Quick Reference

| Modern Feature | Instead of Legacy Pattern | Recommended Syntax |
|---|---|---|
| **Collection Expressions** | `new List<T>() { a, b }` or `new int[] { 1, 2 }` | `List<int> items = [1, 2, 3];` / `int[] all = [..prev, 4, 5];` |
| **Primary Constructors** | Verbose class fields + constructor boilerplate | `public class OrderService(IOrderRepo repo, ILogger<OrderService> logger)` |
| **Backing Field Keyword** | Manual private `_field` just for validation | `public string Name { get => field; set => field = value ?? throw new ArgumentNullException(nameof(value)); }` |
| **Raw String Literals** | Escaped strings `\"` or verbatim `@"\""` | `string json = """{ "key": "value" }""";` / `$$"""{{{variable}}}"""` |
| **Required Properties** | Verbose constructors with 10 arguments | `public required string CustomerId { get; init; }` |
| **Extension Members** | Clunky static classes with `this` methods | `public static class Extensions { extension(Order o) { public bool IsValid => ... } }` |
| **List Patterns** | Length checks + manual index lookups | `if (tokens is ["GET", var path, "HTTP/1.1"])` |

---

## 2. Decision Guide: Type Representation

```mermaid
flowchart TD
    Start["What are the requirements of the type?"] --> Mut{"Requires mutable state?"}
    Mut -- Yes --> Class["class with private/init encapsulation"]
    Mut -- No --> Val{"Value semantics and <= 16 bytes?"}
    Val -- Yes --> RStruct["readonly record struct"]
    Val -- No --> RClass["sealed record class (Default for DTOs/Domain)"]
```

1. **DTOs, API Contracts & Domain Events**: Default to `sealed record class`.
2. **Small Value Objects (coordinates, money, dimensions, keys)**: Use `readonly record struct`.
3. **Services, State Machines & Stateful Components**: Use `class` with primary constructors and dependency injection.

---

## 3. Anti-Patterns to Avoid

- ❌ **DO NOT** declare explicit private backing fields unless targeting legacy C# versions. In C# 14, use `field`.
- ❌ **DO NOT** nest pattern matching more than 2 levels deep; prefer sequential guard clauses or descriptive private methods.
- ❌ **DO NOT** use classic `new List<T>()` or `new T[] { ... }` when collection expressions `[...]` work uniformly across all collection types.
- ❌ **DO NOT** use mutable structs (`record struct` without `readonly`) — mutable value types create insidious copy bugs.
- ❌ **DO NOT** abuse `var` when the inferred type is ambiguous or non-obvious to the reader.
