# Handling Conflicts & Version Overrides

## 1. Version Override (`VersionOverride`)

When a single project in a large solution requires a specific version different from the centralized version (e.g. an integration test validating legacy behavior, or a legacy adapter project):

```xml
<!-- In LegacyAdapter.csproj -->
<ItemGroup>
  <!-- Explicitly overrides the version defined in Directory.Packages.props -->
  <PackageReference Include="Microsoft.Data.SqlClient" VersionOverride="4.8.5" />
</ItemGroup>
```

> **Governance Tip**: Use `VersionOverride` sparingly and document why the override is necessary. Overuse defeats the purpose of Central Package Management.

---

## 2. Conditional Versions by Target Framework

When a multi-targeting library needs different package versions depending on the target framework (e.g. `netstandard2.0` vs `net8.0`):

In `Directory.Packages.props`:
```xml
<ItemGroup Condition="'$(TargetFramework)' == 'netstandard2.0'">
  <PackageVersion Include="Microsoft.Extensions.DependencyInjection" Version="6.0.1" />
</ItemGroup>

<ItemGroup Condition="'$(TargetFramework)' != 'netstandard2.0'">
  <PackageVersion Include="Microsoft.Extensions.DependencyInjection" Version="9.0.0" />
</ItemGroup>
```

---

## 3. Pinning Transitive Dependencies to Fix Vulnerabilities

When a NuGet security vulnerability (Dependabot / CVE) is discovered in a transitive dependency (a package referenced by one of your direct dependencies):
- Instead of adding a fake direct `<PackageReference>` in every project, enable:
  ```xml
  <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
  ```
- Then declare the safe version in `Directory.Packages.props`:
  ```xml
  <PackageVersion Include="System.Text.Encodings.Web" Version="8.0.0" />
  ```
NuGet will force all transitive usages to resolve to the pinned safe version automatically.
