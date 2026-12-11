# Directory.Packages.props Specification

## 1. Supported Items & Properties

| Element | Scope | Purpose |
|---|---|---|
| `<ManagePackageVersionsCentrally>` | Property | Must be `true` to activate CPM for all projects in and below the directory. |
| `<CentralPackageTransitivePinningEnabled>` | Property | When `true`, `<PackageVersion>` entries will also pin indirect (transitive) dependencies to explicit versions. |
| `<PackageVersion Include="..." Version="..." />` | Item | Declares a known package and its centralized version. Does not add the dependency to projects unless referenced via `<PackageReference>`. |
| `<GlobalPackageReference Include="..." Version="..." />` | Item | Automatically adds this package reference to **every project** in the solution (ideal for source-only analyzers or build tools). |
| `<CentralPackageVersionOverrideEnabled>` | Property | Defaults to `true`. When set to `false`, forbids individual projects from using `VersionOverride`. |

---

## 2. Using `GlobalPackageReference` Safely

Use `GlobalPackageReference` exclusively for tools and analyzers that do not emit runtime libraries:

```xml
<ItemGroup>
  <!-- Good: Compiler analyzer only, no runtime DLL footprint -->
  <GlobalPackageReference Include="Microsoft.CodeAnalysis.NetAnalyzers" Version="9.0.0" />
</ItemGroup>
```
> **Caution**: Never place runtime dependencies (e.g. `Newtonsoft.Json` or `Serilog`) inside `<GlobalPackageReference>`, as it forces every project (including lightweight class libraries) to depend on them.
