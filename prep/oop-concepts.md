# Object-Oriented Programming (OOP) Concepts

[Back to Index](README.md)

## The 4 Pillars

### 1. Encapsulation
Bundling data and methods that operate on that data within a class, and hiding internal details.
- **Tool**: Access Modifiers (`private`, `public`, `protected`, `internal`).
- **Benefit**: Security, controlled access.

### 2. Abstraction
Hiding complex implementation details and showing only necessary features of the object.
- **Tool**: `abstract` classes, `interfaces`.
- **Benefit**: Reduces complexity, isolates impact of changes.

### 3. Inheritance
Mechanism where a new class derives properties and behavior from an existing class.
- **Tool**: `:` syntax. `base` keyword.
- **Benefit**: Code reusability.

### 4. Polymorphism
Ability of objects to take on many forms.
- **Compile-time**: Method Overloading (same name, diff params).
- **Run-time**: Method Overriding (`virtual`/`override`).

## Abstract Class vs Interface

| feature | Abstract Class | Interface |
|---------|----------------|-----------|
| **Implementation** | Can have both abstract (no body) and non-abstract methods. | C# 8.0+: Default implementations allowed. Traditionally just contracts. |
| **Inheritance** | Single class inheritance. | Multiple interface implementation. |
| **Fields** | Can have fields/state. | Cannot have instance fields (stateless). |
| **Access Modifiers** | Allowed. | Members are public by default. |

```csharp
// Abstract Class
public abstract class Animal {
    public abstract void MakeSound(); // Must override
    public void Sleep() { Console.WriteLine("Zzz"); } // Shared logic
}

// Interface
public interface IMovable {
    void Move();
}

public class Dog : Animal, IMovable {
    public override void MakeSound() => Console.WriteLine("Bark");
    public void Move() => Console.WriteLine("Run");
}
```

## `sealed` Keyword
Prevents inheritance of a class or overriding of a method.

```csharp
public sealed class FinalClass { }
// public class Derived : FinalClass { } // Error
```
