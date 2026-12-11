# Project Setup & CLI Execution Guide

## 1. Project Configuration (`.csproj`)

Create a dedicated console project for benchmarks. Always target Release mode with optimization enabled:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFrameworks>net8.0;net9.0</TargetFrameworks>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <Optimize>true</Optimize>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="BenchmarkDotNet" Version="0.14.*" />
  </ItemGroup>
</Project>
```

### Entry Point (`Program.cs`)
```csharp
using BenchmarkDotNet.Running;

// Automatically discovers and runs benchmarks based on CLI arguments
BenchmarkSwitcher.FromAssembly(typeof(Program).Assembly).Run(args);
```

---

## 2. CLI Execution Flags

Always run with `dotnet run -c Release`:

```bash
# Standard run in Release mode:
dotnet run -c Release

# Fast sanity check (verifies compilation and exceptions with 1 iteration):
dotnet run -c Release -- --job Dry

# Fast iteration during benchmark development (fewer iterations):
dotnet run -c Release -- --job Short

# Filter to run a specific class or method:
dotnet run -c Release -- --filter "*SpanSlice*"

# Filter by category:
dotnet run -c Release -- --anyCategories Parsing Serialization
```

---

## 3. Reading Results

BenchmarkDotNet generates outputs in `BenchmarkDotNet.Artifacts/results/`:
- `*-report-github.md`: Formatted Markdown table containing:
  - **Mean**: Arithmetic average time per operation.
  - **Error**: Half of 99.9% confidence interval.
  - **StdDev**: Standard deviation of all measurements.
  - **Ratio**: Relative performance compared to the `Baseline = true` benchmark.
  - **Allocated**: Total managed heap bytes allocated per operation.
