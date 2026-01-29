# C# Language Basics & Data Types

[Back to Index](README.md)

## Value vs Reference Types

| Type | Memory Location | Behavior | Examples |
|------|-----------------|----------|----------|
| **Value Type** | Stack | Holds actual data. Copying creates distinct copy. | `int`, `bool`, `double`, `struct`, `enum` |
| **Reference Type** | Heap (pointer on Stack) | Holds memory address. Copying allows both to point to same data. | `class`, `string`, `interface`, `delegate`, `array` |

## Boxing and Unboxing

- **Boxing**: Conversion of a value type to a reference type (`object`). Expensive (allocation).
- **Unboxing**: Conversion of a boxed reference type back to a value type.

```csharp
int i = 123;
object o = i; // Boxing
int j = (int)o; // Unboxing
```

## `var` vs `dynamic`

- **`var`**: Statically typed. Type inferred at **compile time**. Usage in IntelliSense.
- **`dynamic`**: Dynamically typed. Type resolved at **runtime**. No IntelliSense.

```csharp
var v = 10; // Compiled as int
dynamic d = 10; 
d = "hello"; // Valid, type changes at runtime
// v = "hello"; // Compiler Error
```

## `string` vs `StringBuilder`

- **`string`**: Immutable. String operations create new instances.
- **`StringBuilder`**: Mutable buffer. Efficient for extensive string manipulations (loops).

```csharp
// Inefficient (creates garbage)
string s = "";
for (int i = 0; i < 1000; i++) s += i;

// Efficient
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) sb.Append(i);
```
