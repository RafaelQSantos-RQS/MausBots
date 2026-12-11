# C# 12, 13 & 14 Feature Catalog & Migration Guide

## 1. C# 12 Highlights (.NET 8)

### Collection Expressions & Spread Operator (`..`)
Collection expressions provide a unified syntax `[...]` to initialize arrays, `Span<T>`, `ReadOnlySpan<T>`, `List<T>`, `HashSet<T>`, and custom collections implementing `IEnumerable`.

```csharp
// Single unified syntax across all collection types:
int[] array = [1, 2, 3];
List<string> list = ["Alpha", "Beta", "Gamma"];
Span<char> span = ['A', 'B', 'C'];
ReadOnlySpan<byte> bytes = [0x01, 0x02, 0xFF];

// Spread operator (..) flattens existing sequences without allocations:
int[] first = [1, 2];
int[] second = [3, 4];
int[] combined = [..first, ..second, 5, 6]; // [1, 2, 3, 4, 5, 6]
```

### Primary Constructors for Classes and Structs
Simplifies dependency injection and eliminates repetitive field assignments:

```csharp
// Before (C# 11):
public class OrderProcessor
{
    private readonly IOrderRepository _repository;
    private readonly ILogger<OrderProcessor> _logger;

    public OrderProcessor(IOrderRepository repository, ILogger<OrderProcessor> logger)
    {
        _repository = repository;
        _logger = logger;
    }
}

// After (C# 12+):
public class OrderProcessor(IOrderRepository repository, ILogger<OrderProcessor> logger)
{
    public async Task ProcessAsync(Guid orderId, CancellationToken ct)
    {
        logger.LogInformation("Processing order {OrderId}", orderId);
        var order = await repository.GetByIdAsync(orderId, ct);
        // ...
    }
}
```

### Ref Readonly Parameters & Default Lambda Parameters
- `ref readonly T`: Pass value types by reference to avoid copying while preventing caller mutation.
- Default lambda parameters:
  ```csharp
  var greet = (string name = "World") => $"Hello, {name}!";
  ```

---

## 2. C# 13 Highlights (.NET 9)

### `params Collections`
The `params` keyword is no longer restricted to arrays (`params T[]`). It now accepts `params ReadOnlySpan<T>`, `params Span<T>`, `params List<T>`, and `params IEnumerable<T>`, allowing zero-allocation argument passing:

```csharp
// Allocates zero heap memory when called!
public static int Sum(params ReadOnlySpan<int> numbers)
{
    int total = 0;
    foreach (var n in numbers)
        total += n;
    return total;
}

// Caller:
int result = Sum(1, 2, 3, 4, 5); // Stack allocated span
```

### Enhanced `lock` Object (`System.Threading.Lock`)
.NET 9 introduces a dedicated `System.Threading.Lock` struct that offers cleaner semantics and higher performance than locking on `new object()`:

```csharp
public class SafeCounter
{
    private readonly Lock _gate = new();
    private int _count;

    public void Increment()
    {
        lock (_gate) // Uses EnterScope under the hood
        {
            _count++;
        }
    }
}
```

### New Escape Sequence `\e`
C# 13 introduces `\e` as an escape sequence for ESC (character code 27 / `\x1b`), ideal for ANSI terminal formatting:
```csharp
Console.WriteLine("\e[32mSuccess!\e[0m");
```

---

## 3. C# 14 Highlights (.NET 10)

### The `field` Contextual Keyword
Access the compiler-generated backing field in property getters or setters without manually declaring a private variable:

```csharp
public class UserAccount
{
    // Validate or transform without declaring private string _email;
    public string Email
    {
        get => field;
        set => field = !string.IsNullOrWhiteSpace(value) 
            ? value.Trim().ToLowerInvariant() 
            : throw new ArgumentException("Email cannot be empty.", nameof(value));
    }

    // Lazy initialization using field:
    public IReadOnlyList<string> Roles
    {
        get => field ??= LoadRolesFromDatabase();
    }
}
```

### Extension Members Syntax
C# 14 introduces dedicated `extension` blocks inside static classes. This supports extension properties and static extension members:

```csharp
public static class CustomerExtensions
{
    // Extension on instances of Customer:
    extension(Customer customer)
    {
        public bool IsVip => customer.LifetimeSpend > 10_000m;
        
        public string FormattedSummary() => 
            $"{customer.Name} ({customer.Tier}) - ${customer.LifetimeSpend:N2}";
    }

    // Static extension on Customer type itself:
    extension(Customer)
    {
        public static Customer Anonymous => new("Guest", CustomerTier.Standard, 0m);
    }
}
```
