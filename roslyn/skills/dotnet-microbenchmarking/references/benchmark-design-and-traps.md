# Benchmark Design & Measurement Traps

## 1. Dead Code Elimination (DCE)

The JIT compiler analyzes IL to detect code whose output has no observable side effect. If an operation produces a value that is never read or returned, the JIT optimizes away the computation entirely:

```csharp
// ❌ BROKEN: The JIT compiler deletes the loop computation! Measures ~0.0001 ns.
[Benchmark]
public void CalculateHash()
{
    var hash = HashAlgorithm.Compute(data); // Unused local variable!
}

// ✅ FIXED (Option 1): Return the result
[Benchmark]
public byte[] CalculateHash()
{
    return HashAlgorithm.Compute(data);
}

// ✅ FIXED (Option 2): Consume with Consumer
[Benchmark]
public void ConsumeResults(Consumer consumer)
{
    var hash = HashAlgorithm.Compute(data);
    consumer.Consume(hash);
}
```

---

## 2. Constant Folding Trap

When arguments are known compile-time literals, the C# compiler and JIT evaluate math, string concatenations, or pure methods during build time:

```csharp
// ❌ BROKEN: The compiler computes 10 * 20 * 30 at compile-time!
[Benchmark]
public int Multiply() => 10 * 20 * 30;

// ✅ FIXED: Store inputs in instance fields or [Params]
private int _a = 10;
private int _b = 20;
private int _c = 30;

[Benchmark]
public int Multiply() => _a * _b * _c;
```

---

## 3. Setup Scopes: `[GlobalSetup]` vs `[IterationSetup]`

- **`[GlobalSetup]`**: Runs once per benchmark case before any warmup or measurement iterations begin. Place expensive mock creation, large file reads, database in-memory setups, or pre-allocated collections here. Its execution time is **not** included in the benchmark report.
- **`[IterationSetup]`**: Runs before *every single iteration*. Use this **only** if the benchmark mutates a data structure in a destructive way that cannot be reused across iterations.
  > **Warning**: `[IterationSetup]` can perturb measurement accuracy on micro-operations (< 100ns). Avoid it whenever possible by operating on independent items or slices.
