---
name: dotnet-central-package-management
description: ">-"
---

# NuGet Central Package Management (CPM) Engineering Guide

Comprehensive guide for migrating, configuring, and governing NuGet dependencies centrally across all projects in a .NET solution using `Directory.Packages.props`.

---

## Agentic RAG — Reference Navigation Matrix

When converting solutions or managing central dependencies, consult the offline reference manuals in [references/](./references/):

| Area of Concern | Reference Document | Key Topics Covered |
|---|---|---|
| **Specification & Features** | [Directory.Packages.props Specification](./references/directory-packages-props-spec.md) | `ManagePackageVersionsCentrally`, `PackageVersion`, `GlobalPackageReference`, pinning transitives (`CentralPackageTransitivePinningEnabled`). |
| **Migration Workflow** | [CPM Migration Workflow](./references/cpm-migration-workflow.md) | Step-by-step conversion procedure, gathering package inventories, stripping `Version="..."` from `.csproj` files, build verification. |
| **Conflicts & Overrides** | [Handling Conflicts & Overrides](./references/handling-conflicts-and-overrides.md) | Version conflict triage strategies, `VersionOverride`, conditional versions by TargetFramework, security advisories. |

---

## 1. How Central Package Management Works

Before CPM, every individual `.csproj` file had to hardcode package versions:
```xml
<!-- In ProjectA.csproj -->
<PackageReference Include="Newtonsoft.Json" Version="13.0.1" />

<!-- In ProjectB.csproj (Out of sync!) -->
<PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
```

With CPM, versions are defined **once** in `Directory.Packages.props`, and projects simply declare which packages they consume:

```mermaid
flowchart TD
    Central["Directory.Packages.props<br/><i>&lt;PackageVersion Include='Newtonsoft.Json' Version='13.0.3' /&gt;</i>"]
    Central --> P1["ProjectA.csproj<br/><i>&lt;PackageReference Include='Newtonsoft.Json' /&gt;</i>"]
    Central --> P2["ProjectB.csproj<br/><i>&lt;PackageReference Include='Newtonsoft.Json' /&gt;</i>"]
    Central --> P3["ProjectC.csproj<br/><i>&lt;PackageReference Include='Newtonsoft.Json' /&gt;</i>"]
```

---

## 2. Directory.Packages.props Starter Template

Place `Directory.Packages.props` at the root of your repository:

```xml
<Project>
  <PropertyGroup>
    <!-- 1. Enable Central Package Management -->
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    
    <!-- 2. Optionally pin transitive dependencies when versions conflict -->
    <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
  </PropertyGroup>

  <!-- 3. Define package versions centrally -->
  <ItemGroup>
    <PackageVersion Include="Microsoft.Extensions.Logging" Version="9.0.0" />
    <PackageVersion Include="System.Text.Json" Version="9.0.0" />
    <PackageVersion Include="xunit" Version="2.9.2" />
    <PackageVersion Include="NSubstitute" Version="5.3.0" />
  </ItemGroup>

  <!-- 4. Universal global references (applied to every project automatically) -->
  <ItemGroup>
    <GlobalPackageReference Include="SonarAnalyzer.CSharp" Version="10.4.0.108396" />
  </ItemGroup>
</Project>
```
