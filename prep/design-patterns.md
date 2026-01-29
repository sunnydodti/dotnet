# Design Patterns

[Back to Index](README.md)

Reusable solutions to common software design problems.

## Creational Patterns
Focused on object creation mechanisms.
- **Singleton**: Ensures a class has only one instance and provides a global access point.
- **Factory Method**: Defines an interface for creating objects but lets subclasses alter the type of objects created.
- **Builder**: Constructs complex objects step by step.

## Structural Patterns
Focused on object composition (how classes interact).
- **Adapter**: Allows incompatible interfaces to work together (Wrapper).
- **Decorator**: Dynamically adds behavior to an object without altering its structure.
- **Facade**: Provides a simplified interface to a complex library or subsystem.

## Behavioral Patterns
Focused on communication between objects.
- **Observer**: Subscription mechanism to notify multiple objects about events.
- **Strategy**: Defines a family of algorithms, puts each in a separate class, and makes their objects interchangeable.
- **Command**: Encapsulates a request as an object (good for undo/redo).

## Example: Singleton (Thread-Safe)

```csharp
public sealed class Singleton {
    private static readonly Singleton _instance = new Singleton();
    
    // Private constructor
    private Singleton() { }
    
    public static Singleton Instance => _instance;
}
```

## Example: Factory

```csharp
public interface ITransport { void Deliver(); }
public class Truck : ITransport { public void Deliver() => Console.WriteLine("Road"); }
public class Ship : ITransport { public void Deliver() => Console.WriteLine("Sea"); }

public static class TransportFactory {
    public static ITransport Create(string type) => type switch {
        "land" => new Truck(),
        "sea" => new Ship(),
        _ => throw new Exception("Unknown")
    };
}
```
