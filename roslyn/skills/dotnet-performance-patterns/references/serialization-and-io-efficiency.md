# Serialization & I/O Efficiency

## 1. System.Text.Json Source Generators

Standard JSON serialization uses runtime reflection to inspect property names and types, adding CPU overhead and blocking Native AOT compilation.

### Compile-Time Serialization:
```csharp
[JsonSerializable(typeof(ProductDto))]
[JsonSerializable(typeof(List<ProductDto>))]
public partial class AppJsonSerializerContext : JsonSerializerContext
{
}

// High-speed serialization using pre-computed metadata:
byte[] utf8Json = JsonSerializer.SerializeToUtf8Bytes(
    products, 
    AppJsonSerializerContext.Default.ListProductDto);
```

### In ASP.NET Core `Program.cs`:
```csharp
builder.Services.ConfigureHttpJsonOptions(options =>
{
    options.SerializerOptions.TypeInfoResolverChain.Insert(0, AppJsonSerializerContext.Default);
});
```

---

## 2. High-Throughput Stream Processing

When reading large payloads or network streams, avoid buffering the entire stream into a `MemoryStream` or string:

```csharp
// Stream directly from HTTP response to deserializer:
using var response = await httpClient.GetAsync("/api/heavy-catalog", HttpCompletionOption.ResponseHeadersRead, ct);
response.EnsureSuccessStatusCode();

await using var stream = await response.Content.ReadAsStreamAsync(ct);
var catalog = await JsonSerializer.DeserializeAsync<CatalogResponse>(
    stream, 
    AppJsonSerializerContext.Default.CatalogResponse, 
    ct);
```
- `HttpCompletionOption.ResponseHeadersRead`: Returns as soon as headers arrive without waiting to buffer the entire body into memory.
- `ReadAsStreamAsync()`: Streams directly through the JSON parser.
