# Collections & LINQ on Hot Paths

## 1. Always Pre-Size Collections

When building lists or dictionaries of known size, passing `capacity` eliminates resizing re-allocations and array copy cycles:

```csharp
// ❌ SLOW: Grows through capacities 4, 8, 16, 32, 64... copying elements each time
var list = new List<OrderDto>();
foreach (var item in rawOrders)
    list.Add(Map(item));

// ✅ FAST: Pre-allocates exact capacity once
var list = new List<OrderDto>(capacity: rawOrders.Count);
foreach (var item in rawOrders)
    list.Add(Map(item));
```

---

## 2. `FrozenDictionary<K, V>` and `FrozenSet<T>` (.NET 8+)

For read-only lookup tables created once during startup and read repeatedly throughout the application lifecycle:

```csharp
public static class ContentTypeLookup
{
    // 2-3x faster lookups than standard Dictionary; perfectly optimized internal hash table
    public static readonly FrozenDictionary<string, string> Extensions = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase)
    {
        [".json"] = "application/json",
        [".html"] = "text/html",
        [".xml"]  = "application/xml",
        [".png"]  = "image/png"
    }.ToFrozenDictionary(StringComparer.OrdinalIgnoreCase);
}
```

---

## 3. LINQ Allocation Pitfalls in Tight Loops

LINQ is readable, modern, and highly vectorized for numerical operations (`Sum`, `Average`, `Min`, `Max`). However, inside loops executing 100,000+ times per second:
1. `.Where(...)` and `.Select(...)` allocate iterator state machines (`IEnumerable<T>`).
2. Lambdas referencing local variables allocate closures on the heap.
3. Boxing occurs if value types are cast through non-generic enumerators.

```csharp
// ❌ IN HOT LOOP: Allocates closure + delegate + iterator objects every iteration
for (int i = 0; i < requests.Count; i++)
{
    int currentId = requests[i].Id;
    var match = source.FirstOrDefault(x => x.Id == currentId); // Allocates closure!
}

// ✅ IN HOT LOOP: Fast foreach with struct enumerator (Zero allocations)
for (int i = 0; i < requests.Count; i++)
{
    int targetId = requests[i].Id;
    Item? match = null;
    foreach (var item in source)
    {
        if (item.Id == targetId)
        {
            match = item;
            break;
        }
    }
}
```
