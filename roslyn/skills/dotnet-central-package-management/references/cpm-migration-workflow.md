# CPM Migration Workflow: Step-by-Step

## 1. Step 1: Preflight Audit

Verify that all projects use the modern `<PackageReference>` format.
- If any project still uses legacy `packages.config`, you **must** migrate to `PackageReference` first before enabling CPM.

---

## 2. Step 2: Extract & Consolidate Dependencies

Collect every unique package reference across all `.csproj` files:

```bash
# In Linux / macOS / Bash: Extract all package names and versions
grep -r -h "<PackageReference" **/*.csproj | sort -u
```

1. Create `Directory.Packages.props` at the solution root.
2. For each package appearing with different versions, select a single target version (usually the highest stable version).
3. Populate `<PackageVersion Include="PkgName" Version="X.Y.Z" />` entries in `Directory.Packages.props`.

---

## 3. Step 3: Strip `Version` Attributes from `.csproj` Files

In every `.csproj` file, remove the `Version="..."` attribute from all `<PackageReference>` tags:

```xml
<!-- Before: -->
<ItemGroup>
  <PackageReference Include="FluentValidation" Version="11.9.0" />
  <PackageReference Include="MediatR" Version="12.2.0" />
</ItemGroup>

<!-- After (Clean and version-free!): -->
<ItemGroup>
  <PackageReference Include="FluentValidation" />
  <PackageReference Include="MediatR" />
</ItemGroup>
```

---

## 4. Step 4: Validate Build & Restore

Run a full solution restore and build:

```bash
dotnet restore --no-cache
dotnet build --no-incremental
```
Confirm that:
- Zero errors occur.
- No `NU1507` warnings (which occur when projects specify versions while CPM is enabled).
- All unit tests pass with the consolidated versions.
