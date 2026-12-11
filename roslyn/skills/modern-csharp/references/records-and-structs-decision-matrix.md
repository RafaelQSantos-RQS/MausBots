# Records, Structs & Classes Decision Matrix

## Decision Framework

| Characteristic | `class` | `record class` | `readonly record struct` | `ref struct` / `readonly ref struct` |
|---|---|---|---|---|
| **Storage Location** | Managed Heap | Managed Heap | Thread Stack / Inline in container | Thread Stack only (never boxed) |
| **Equality Semantics** | Reference equality (`object.ReferenceEquals`) | Value equality (field-by-field comparison) | Value equality (compiler-generated bitwise/field) | Not comparable with `object.Equals` (no boxing) |
| **Default Immutability** | Mutable unless crafted with `readonly` | Immutable by default (`init` positional) | Fully immutable (`readonly` enforced) | Dependent on definition |
| **Non-destructive Mutation (`with`)** | Not supported | Supported (`user with { Age = 25 }`) | Supported | Supported |
| **Inheritance Support** | Single inheritance supported | Single inheritance within records | No inheritance (implements interfaces in C# 10+) | No interface or inheritance |
| **GC Pressure** | Generates allocation & GC work | Generates allocation & GC work | Zero heap allocations if not boxed | Strictly zero heap allocations |
| **Recommended Use Cases** | Services, complex domain entities with lifecycle, state machines | DTOs, API Requests/Responses, Domain Events, Value Objects (> 16 bytes) | Small Value Objects (Points, Money, Vector2, Coordinates <= 16 bytes) | High-performance parsers, Span wrappers, zero-alloc buffers |

---

## Detailed Patterns

### 1. `sealed record class` for DTOs and Contracts
Positional records provide automatic constructor, deconstruction, `IEquatable<T>`, and `ToString()`:

```csharp
// Clean, immutable DTO with automatic value semantics
public sealed record CustomerDto(
    Guid Id,
    string FullName,
    string Email,
    IReadOnlyList<string> Tags
);
```

### 2. `readonly record struct` for High-Performance Value Types
Prevent GC overhead for frequently instantiated items:

```csharp
public readonly record struct GeoLocation(double Latitude, double Longitude)
{
    public bool IsEquator => Math.Abs(Latitude) < 0.0001;
}

// In-place copy with modification:
var origin = new GeoLocation(0.0, 0.0);
var shifted = origin with { Latitude = 45.0 };
```

### 3. Object Initializers with `required` and `init`
Eliminate large constructors with many optional parameters while guaranteeing required fields:

```csharp
public sealed class CreateInvoiceCommand
{
    public required Guid CustomerId { get; init; }
    public required decimal Amount { get; init; }
    public string Currency { get; init; } = "BRL";
    public string? Notes { get; init; }
}

// Compiler forces CustomerId and Amount:
var cmd = new CreateInvoiceCommand
{
    CustomerId = Guid.NewGuid(),
    Amount = 1500.00m
};
```
