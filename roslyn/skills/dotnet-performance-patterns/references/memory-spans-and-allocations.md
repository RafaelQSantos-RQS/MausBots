# Memory, Spans & Zero-Allocation Patterns

## 1. Zero-Allocation Slicing with `ReadOnlySpan<char>`

In string-processing hot paths, calling `.Substring()` or `.Split()` allocates new string instances on the managed heap. `ReadOnlySpan<char>` provides a pointer + length view over existing memory with zero allocations.

```csharp
// ❌ SLOW: Allocates 2 new strings on every call
public static string ExtractDomainLegacy(string email)
{
    int atIndex = email.IndexOf('@');
    if (atIndex == -1) return string.Empty;
    return email.Substring(atIndex + 1); // Heap allocation!
}

// ✅ FAST: Slices the existing string; ZERO heap allocations
public static ReadOnlySpan<char> ExtractDomain(ReadOnlySpan<char> email)
{
    int atIndex = email.IndexOf('@');
    return atIndex == -1 ? ReadOnlySpan<char>.Empty : email[(atIndex + 1)..];
}
```

---

## 2. Reusing Buffers with `ArrayPool<T>`

When working with transient buffers (e.g., encryption, compression, stream reading), avoid allocating `new byte[bufferSize]`:

```csharp
public async Task ProcessStreamAsync(Stream stream, CancellationToken ct)
{
    byte[] buffer = ArrayPool<byte>.Shared.Rent(4096);
    try
    {
        int bytesRead;
        while ((bytesRead = await stream.ReadAsync(buffer.AsMemory(0, 4096), ct)) > 0)
        {
            ProcessChunk(buffer.AsSpan(0, bytesRead));
        }
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buffer, clearArray: false);
    }
}
```
> **Rule of ArrayPool**:
> - Always wrap `Return()` in a `finally` block.
> - The rented array's `.Length` may be larger than requested. Always track the active slice length separately.

---

## 3. Safe `stackalloc` with Spans

For small, fixed-size temporary buffers (< 1 KB):

```csharp
public static bool FormatGuid(Guid id, Span<char> destination)
{
    Span<char> buffer = stackalloc char[36]; // Allocated on the stack, not on the GC heap
    if (id.TryFormat(buffer, out int charsWritten))
    {
        buffer.CopyTo(destination);
        return true;
    }
    return false;
}
```
> **Security Warning**: Never use `stackalloc` with unbounded user input or in recursive calls; doing so can cause `StackOverflowException`.
