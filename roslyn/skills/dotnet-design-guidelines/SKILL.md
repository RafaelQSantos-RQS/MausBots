---
name: dotnet-design-guidelines
description: ">-"
---

# .NET Framework Design Guidelines

Comprehensive architectural rules and design conventions for C# and .NET libraries, derived from the Microsoft Framework Design Guidelines (*Conventions, Idioms, and Patterns for Reusable .NET Libraries* by Krzysztof Cwalina and Brad Abrams).

The guidelines use four normative recommendation levels:
- **DO**: Essential rule; mandatory unless there is an extraordinary and justifiable reason.
- **CONSIDER**: Strong recommendation; follow unless a specific trade-off dictates otherwise.
- **AVOID**: Discouraged practice; acceptable only in rare, well-documented scenarios.
- **DO NOT**: Strictly forbidden anti-pattern; indicates bad design or broken semantics.

---

## Agentic RAG — Reference Navigation Matrix

When solving specific problems or conducting code reviews, consult the authoritative chapters in [references/](./references/):

| Area of Concern | Start Here | Sub-topics / Details |
|---|---|---|
| **Naming & Casing** | [Naming Overview](./references/naming-guidelines.md) | [Capitalization](./references/capitalization-conventions.md) • [General Naming](./references/general-naming-conventions.md) • [Assemblies & Namespaces](./references/names-of-namespaces.md) • [Types](./references/names-of-classes-structs-and-interfaces.md) • [Members](./references/names-of-type-members.md) • [Parameters](./references/naming-parameters.md) • [Resources](./references/naming-resources.md) |
| **Type Design** | [Type Design Overview](./references/type.md) | [Class vs Struct](./references/choosing-between-class-and-struct.md) • [Interfaces](./references/interface.md) • [Abstract Classes](./references/abstract-class.md) • [Structs](./references/struct.md) • [Enums](./references/enum.md) • [Static Classes](./references/static-class.md) • [Nested Types](./references/nested-types.md) |
| **Member Design** | [Member Design Overview](./references/member.md) | [Properties](./references/property.md) • [Constructors](./references/constructor.md) • [Parameters](./references/parameter-design.md) • [Overloading](./references/member-overloading.md) • [Events](./references/event.md) • [Fields](./references/field.md) • [Extension Methods](./references/extension-methods.md) • [Operators](./references/operator-overloads.md) |
| **Resource Management** | [Common Patterns](./references/common-design-patterns.md) | [Dispose Pattern](./references/dispose-pattern.md) • [Dependency Properties](./references/dependency-properties.md) |
| **Exceptions & Errors** | [Exceptions Overview](./references/exceptions.md) | [Exception Throwing](./references/exception-throwing.md) • [Standard Exception Types](./references/using-standard-exception-types.md) • [Exceptions & Performance](./references/exceptions-and-performance.md) |
| **Extensibility** | [Extensibility Overview](./references/designing-for-extensibility.md) | [Unsealed Classes](./references/unsealed-classes.md) • [Virtual Members](./references/virtual-members.md) • [Protected Members](./references/protected-members.md) • [Sealing](./references/sealing.md) • [Abstractions](./references/abstractions-abstract-types-and-interfaces.md) |
| **Collections & Data** | [Usage Overview](./references/usage-guidelines.md) | [Collections](./references/guidelines-for-collections.md) • [Arrays](./references/arrays.md) • [Attributes](./references/attributes.md) • [Serialization](./references/serialization.md) • [Equality](./references/equality-operators.md) |

---

## 1. Naming & Capitalization Conventions

### Capitalization Rules
- **PascalCasing**: Namespaces, types (classes, structs, enums, delegates, interfaces), methods, properties, events, and public constants.
- **camelCasing**: Method parameters and local variables.
- **Acronyms**:
  - Two-letter acronyms: Capitalize both letters in PascalCase (`IOStream`, `DBNull`, `UIElement`) and both lowercase at start of camelCase (`ioStream`, `dbNull`).
  - Three or more letters: Capitalize only the first letter (`HtmlDocument`, `XmlWriter`, `htmlDocument`, `xmlWriter`).

### Type & Identifier Naming
- **Interfaces**: Prepend with capital `I` (e.g., `IDisposable`, `IList<T>`).
- **Do Not Prefix Types**: Do NOT prefix classes with `C` or structs with `S`. Generic type parameters use `T` (e.g., `T`, `TOutput`, `TKey`).
- **Enums**: Singular name for normal enums (`FileAccess`), plural name for bit field flags (`FileAttributes`, `[Flags]`).
- **Exceptions**: Always suffix with `Exception` (e.g., `InvalidOperationException`).
- **Attributes**: Always suffix with `Attribute` (e.g., `SerializableAttribute`).
- **Events**: Use present/past tense verbs (`Closing`, `Closed`). Suffix event arguments with `EventArgs`.

---

## 2. Type Design Guidelines

### Class vs Struct Decision Matrix

| Criterion | Choose `class` (Default) | Choose `struct` |
|---|---|---|
| **Semantics** | Reference identity, complex behavior | Value semantics (acts like primitive number, point, color) |
| **Instance Size** | > 16 bytes | Small (<= 16 bytes) |
| **Mutability** | Mutable or immutable | Always immutable (`readonly struct`) |
| **Lifetime & Boxing** | Long-lived, polymorphic, boxed frequently | Short-lived, localized, rarely boxed to object/interfaces |

- **DO NOT** declare a `struct` unless it is immutable and meets the size and value-semantic criteria.
- **DO NOT** provide a default constructor for a struct unless required by modern C# versions, and ensure default state is valid.

### Interfaces vs Abstract Classes
- **CONSIDER** defining an abstract class rather than an interface when designing reusable library components that will evolve over time (adding members to an abstract class is non-breaking with default implementations).
- **DO** use interfaces to provide polymorphic behavior for both structs and classes, or to define decoupled contracts across disparate hierarchies.

---

## 3. Member Design Guidelines

### Properties vs Methods

| Use a **Property** when: | Use a **Method** when: |
|---|---|
| The operation represents a logical data attribute or state. | The operation is expensive, slow, or does I/O. |
| The call is idempotent (calling it twice yields the same result). | The operation produces observable side-effects. |
| The getter runs in $O(1)$ or very cheap time complexity. | The order of calls matters or requires parameters. |
| The getter does NOT throw exceptions under normal state. | The operation performs a type conversion (e.g., `ToByteArray()`). |
| Returning a fresh copy of an internal collection is avoided. | The operation is asynchronous (`Task<T>`). |

- **DO NOT** make properties throw exceptions from getters unless the object is in an invalid state (`InvalidOperationException`).
- **DO NOT** provide write-only properties.

### Constructors & Parameter Design
- **DO** minimal work in constructors. A constructor should simply store parameters into fields or properties.
- **DO NOT** call virtual members from constructors (the derived type will be invoked before its constructor runs).
- **DO** validate all public arguments eagerly at method entry:
  ```csharp
  ArgumentNullException.ThrowIfNull(service); // .NET 6+
  ```
- **DO** prefer the least-restrictive type for inputs (`IEnumerable<T>`, `IReadOnlyList<T>`) and the most-specific type for return values (`List<T>`, concrete type).

---

## 4. The Canonical Dispose Pattern

Use when a class owns unmanaged resources (handles, native memory) or disposable managed objects:

```csharp
public class ResourceHolder : IDisposable
{
    private bool _disposed;
    private SafeHandle _handle; // Unmanaged resource wrapper

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;

        if (disposing)
        {
            // Free managed disposable objects
            _handle?.Dispose();
        }

        // Free unmanaged native resources directly held (if any)

        _disposed = true;
    }

    // Finalizer ONLY required if class directly holds raw unmanaged pointers/handles
    ~ResourceHolder()
    {
        Dispose(disposing: false);
    }
}
```

- **DO NOT** implement a finalizer (`~Class`) if the class only holds managed disposable objects. Rely exclusively on `SafeHandle` or standard `Dispose()`.
- **DO** make `Dispose()` idempotent; multiple invocations must not throw.

---

## 5. Exceptions & Error Handling

- **DO NOT** throw generic `System.Exception`, `System.SystemException`, or `NullReferenceException`.
- **DO** use the standard framework exceptions:
  - `ArgumentNullException`: Parameter was unexpectedly `null`.
  - `ArgumentOutOfRangeException`: Value outside permitted numeric or enum range.
  - `ArgumentException`: Parameter is otherwise invalid (e.g., empty string or bad enum value).
  - `InvalidOperationException`: The call is inappropriate given the object's current state.
  - `NotSupportedException`: The operation is deliberately not supported by this implementation.
  - `ObjectDisposedException`: Member called on an already disposed object.
- **DO NOT** use exceptions for normal control flow.
- **DO** provide the **Tester-Doer** or **Try-Parse** pattern for operations that can fail in predictable scenarios:
  ```csharp
  // Try-Parse Pattern
  public bool TryGetValue(string key, out string value);
  ```

---

## 6. Collections & Usage Guidelines

- **DO NOT** return `null` from a collection-returning method or property. Return an empty array (`Array.Empty<T>()`), empty enumerable, or empty collection instead.
- **DO NOT** use `ArrayList`, `Hashtable`, or non-generic collections. Always use generic collections (`List<T>`, `Dictionary<TKey, TValue>`).
- **DO** prefer read-only collection interfaces (`IReadOnlyList<T>`, `IReadOnlyDictionary<TKey, TValue>`) for public exposed properties.

---

## 7. Strict Negative Rules (Anti-Patterns to Reject)

1. ❌ **No Hungarian Notation:** Never prefix identifiers with data types (e.g., `strName`, `iCount`, `btnSubmit`).
2. ❌ **No Underscores in Public APIs:** Never use leading, trailing, or internal underscores in public or protected names (`_name`, `Do_Something`). Underscores are reserved for private fields only (`_myField`).
3. ❌ **No Swallowing Exceptions:** Never write `catch (Exception) { }` without re-throwing (`throw;`), logging, or handling gracefully.
4. ❌ **No Public Fields:** Never expose public or protected instance fields. Use properties with private or protected backing fields.
5. ❌ **No Async Void:** Never write `async void` except in UI event handlers. Always return `Task` or `ValueTask`.
6. ❌ **No Empty Catch Blocks on Flow Control:** Never use `try { ... } catch` as a substitute for boolean state checks.
