# Comparison Strategies in BenchmarkDotNet

## 1. Comparing Implementation Approaches (A vs B)

To compare alternative algorithms or libraries side-by-side, designate the legacy or standard implementation with `[Benchmark(Baseline = true)]`:

```csharp
public class JsonSerializationComparison
{
    private readonly Payload _data = new();

    [Benchmark(Baseline = true)]
    public string NewtonsoftJson() => 
        Newtonsoft.Json.JsonConvert.SerializeObject(_data);

    [Benchmark]
    public string SystemTextJsonReflection() => 
        System.Text.Json.JsonSerializer.Serialize(_data);

    [Benchmark]
    public byte[] SystemTextJsonSourceGenerated() => 
        System.Text.Json.JsonSerializer.SerializeToUtf8Bytes(_data, AppJsonContext.Default.Payload);
}
```
The generated report will display a **Ratio** column (1.00 for Baseline, 0.45 for 2x faster, etc.) and an **Alloc Ratio** column.

---

## 2. Multi-Runtime Comparisons (.NET 8 vs .NET 9 vs .NET 10)

Multi-target the benchmark project in the `.csproj`:
```xml
<TargetFrameworks>net8.0;net9.0</TargetFrameworks>
```

Then configure multi-runtime jobs in code or CLI:

```bash
# Run the benchmark against both runtimes in a single comparative execution:
dotnet run -c Release -- --runtimes net8.0 net9.0
```

Or configure programmatically:
```csharp
public class CustomConfig : ManualConfig
{
    public CustomConfig()
    {
        AddJob(Job.Default.WithRuntime(CoreRuntime.Core80).AsBaseline());
        AddJob(Job.Default.WithRuntime(CoreRuntime.Core90));
    }
}
```

---

## 3. Parameter Dimensions (`[Params]`)

Evaluate how algorithms scale as input size grows:

```csharp
[Params(16, 256, 4096, 65536)]
public int BufferSize { get; set; }

[Benchmark]
public void ProcessBuffer()
{
    // Evaluates performance characteristics from small caches (L1) to main RAM
}
```
BDN generates a row for each parameter permutation, clearly illustrating $O(1)$, $O(N)$, or $O(N^2)$ algorithmic scaling in the report.
