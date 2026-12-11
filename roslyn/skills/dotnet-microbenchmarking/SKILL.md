---
name: dotnet-microbenchmarking
description: ">-"
---

# BenchmarkDotNet Microbenchmarking Engineering Guide

Comprehensive guide for designing, authoring, and running statistically sound, reliable microbenchmarks in .NET and C# using BenchmarkDotNet (BDN).

---

## Agentic RAG — Reference Navigation Matrix

When configuring or reviewing microbenchmarks, consult the offline reference manuals in [references/](./references/):

| Area of Concern | Reference Document | Key Topics Covered |
|---|---|---|
| **Benchmark Design & Traps** | [Benchmark Design & Measurement Traps](./references/benchmark-design-and-traps.md) | Dead code elimination, constant folding, setup isolation (`[GlobalSetup]` vs `[IterationSetup]`), parameterization (`[Params]`, `[Arguments]`), avoiding manual loops. |
| **Project Setup & CLI Execution** | [Project Setup & CLI Flags](./references/project-setup-and-cli-flags.md) | `.csproj` configuration, Release mode requirement, fast iteration flags (`--job Dry`, `--job Short`), filter expressions (`--filter`). |
| **Comparative Analysis** | [Comparison Strategies](./references/comparison-strategies.md) | Marking baselines (`[Benchmark(Baseline = true)]`), multi-runtime comparisons (net8.0 vs net9.0 vs net10), package version comparisons, reading Markdown reports. |

---

## 1. Golden Rules of BenchmarkDotNet

```mermaid
flowchart TD
    Setup["[GlobalSetup]<br/><i>Initialize state outside measurement</i>"] --> Run["[Benchmark]<br/><i>Measure single operation without manual loops</i>"]
    Run --> Ret["Return Result<br/><i>Prevent JIT dead code elimination</i>"]
    Ret --> Diag["[MemoryDiagnoser]<br/><i>Track allocations and Gen0/1/2 GCs</i>"]
```

1. **Always Return Results**: Never use `void` benchmark methods without consuming the result. If a calculation result is ignored, the JIT compiler will optimize away the entire method call (Dead Code Elimination). Return the value or pass it to `BenchmarkDotNet.Engines.Consumer`.
2. **Never Add Manual Loops**: BDN automatically controls iteration counts, warmup phases, and invocation counts to achieve statistical significance. Adding `for (int i = 0; i < 1000; i++)` distorts measurements.
3. **Store Inputs in Fields or `[Params]`**: Never benchmark literals (`const` or inline numbers/strings); the JIT will evaluate expressions at compile time (Constant Folding).
4. **Isolate Setup in `[GlobalSetup]`**: Initialization logic must reside in `[GlobalSetup]`. Only use `[IterationSetup]` when state is mutated during each run and cannot be reused.
5. **Always Enable `[MemoryDiagnoser]`**: Captures heap allocations (bytes per operation) alongside execution time, revealing hidden boxing and GC pressure.

---

## 2. Anatomy of a Clean Benchmark Class

```csharp
[MemoryDiagnoser]
[Orderer(SummaryOrderPolicy.FastestToSlowest)]
[RankColumn]
public class StringParsingBenchmark
{
    private string _sampleText = null!;

    [Params(10, 100, 1000)]
    public int Size { get; set; }

    [GlobalSetup]
    public void Setup()
    {
        _sampleText = string.Join(",", Enumerable.Range(1, Size).Select(i => $"ITEM-{i}"));
    }

    [Benchmark(Baseline = true)]
    public int ClassicSplit()
    {
        int count = 0;
        foreach (var item in _sampleText.Split(',')) // Allocates array + strings
            count += item.Length;
        return count;
    }

    [Benchmark]
    public int SpanSlice()
    {
        ReadOnlySpan<char> span = _sampleText.AsSpan();
        int count = 0;
        while (!span.IsEmpty)
        {
            int commaIndex = span.IndexOf(',');
            ReadOnlySpan<char> token = «redacted 10 chars» == -1 ? span : span[..commaIndex];
            count += token.Length;
            span = commaIndex == -1 ? ReadOnlySpan<char>.Empty : span[(commaIndex + 1)..];
        }
        return count;
    }
}
```
