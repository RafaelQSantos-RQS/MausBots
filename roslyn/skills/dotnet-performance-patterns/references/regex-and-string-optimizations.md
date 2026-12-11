# Regex & String Optimizations

## 1. Compile-Time Regex with `[GeneratedRegex]` (.NET 7+)

Traditional `new Regex(...)` parses regex strings at runtime and compiles MSIL dynamically, causing memory allocations and JIT warm-up penalties.

Use the `[GeneratedRegex]` source generator to emit C# code at compile-time:

```csharp
public static partial class ValidationUtilities
{
    // Regex code generated at build time! Zero runtime compilation overhead.
    [GeneratedRegex(@"^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$", RegexOptions.IgnoreCase, matchTimeoutMilliseconds: 250)]
    public static partial Regex EmailRegex();

    public static bool IsValidEmail(string email) => EmailRegex().IsMatch(email);
}
```
> **Security Rule**: Always include `matchTimeoutMilliseconds` to prevent catastrophic backtracking (ReDoS attacks).

---

## 2. Zero-Allocation String Formatting with `string.Create`

When composing formatted strings from parts:

```csharp
public static string FormatOrderCode(int regionId, long orderId)
{
    // Direct zero-copy buffer formatting
    return string.Create(16, (regionId, orderId), (span, state) =>
    {
        state.regionId.TryFormat(span[..4], out _, "D4");
        span[4] = '-';
        state.orderId.TryFormat(span[5..], out _, "D11");
    });
}
```

---

## 3. String Comparisons & Sorting

Never use `.ToLower()` or `.ToUpper()` to compare strings:

```csharp
// ❌ SLOW: Allocates 2 new strings on the heap
if (a.ToLower() == b.ToLower()) { }

// ✅ FAST: Zero allocations, culture-aware or ordinal-safe
if (string.Equals(a, b, StringComparison.OrdinalIgnoreCase)) { }
```
- Use `StringComparison.Ordinal` / `OrdinalIgnoreCase` for technical identifiers, paths, headers, keys, and JSON properties.
- Use `StringComparison.CurrentCulture` / `CurrentCultureIgnoreCase` only for user-facing UI text.
