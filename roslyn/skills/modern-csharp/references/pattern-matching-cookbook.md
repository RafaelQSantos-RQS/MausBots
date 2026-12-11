# Pattern Matching Cookbook

C# pattern matching enables expressive, concise, and type-safe conditional logic without fragile casting or verbose `if-else` chains.

---

## 1. Switch Expressions

Replace imperative `switch` statements with functional, expression-bodied matching:

```csharp
public static decimal CalculateDiscount(Customer customer) => customer switch
{
    { Tier: CustomerTier.Platinum, YearsActive: > 5 } => 0.25m,
    { Tier: CustomerTier.Platinum }                   => 0.20m,
    { Tier: CustomerTier.Gold, TotalSpend: > 1000m }  => 0.15m,
    { Tier: CustomerTier.Gold }                       => 0.10m,
    { IsFirstOrder: true }                            => 0.05m,
    _                                                 => 0.00m
};
```

---

## 2. Property & Positional Patterns

Extract properties inline during condition checks:

```csharp
// Checking multiple properties simultaneously:
if (response is { StatusCode: 200, Body: not null and { Length: > 0 } })
{
    ProcessPayload(response.Body);
}

// Positional pattern using deconstruction:
public static string DescribePoint(Point point) => point switch
{
    (0, 0)          => "Origin",
    (var x, 0)      => $"On X-axis at {x}",
    (0, var y)      => $"On Y-axis at {y}",
    (var x, var y)  => $"Point ({x}, {y})"
};
```

---

## 3. List Patterns (C# 11+)

Match sequence elements, slices, and bounds:

```csharp
public static string ParseCommand(string[] tokens) => tokens switch
{
    []                                   => "No command provided",
    ["help"]                             => "Displaying help menu...",
    ["user", "create", var name]         => $"Creating user: {name}",
    ["user", "delete", var id]           => $"Deleting user #{id}",
    ["calc", .. var nums, "sum"]         => $"Summing {nums.Length} items",
    [var verb, ..]                       => $"Unknown verb: {verb}"
};

// Checking CSV or path headers:
if (csvColumns is ["ID", "Name", "Email", ..])
{
    // Valid schema with extra optional columns
}
```

---

## 4. Logical Patterns (`and`, `or`, `not`)

Combine conditions naturally without nested if-statements:

```csharp
public static bool IsValidStatus(int code) => 
    code is (>= 200 and <= 299) or 304;

public static bool IsWorkingDay(DayOfWeek day) => 
    day is not (DayOfWeek.Saturday or DayOfWeek.Sunday);

if (obj is not null and not "")
{
    // Valid non-empty object
}
```
