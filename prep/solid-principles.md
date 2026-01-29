# SOLID Principles

[Back to Index](README.md)

Five design principles intended to make software designs more understandable, flexible, and maintainable.

## Summary

| Initial | Principle | Description |
|---------|-----------|-------------|
| **S** | **Single Responsibility (SRP)** | A class should have only one reason to change. |
| **O** | **Open/Closed (OCP)** | Open for extension, closed for modification. |
| **L** | **Liskov Substitution (LSP)** | Subtypes must be substitutable for their base types. |
| **I** | **Interface Segregation (ISP)** | Clients should not be forced to depend on methods they do not use. |
| **D** | **Dependency Inversion (DIP)** | Depend on abstractions, not concretions. |

## 1. Single Responsibility Principle (SRP)
Each class does exactly one thing (e.g., Logging, Validation, Data Access).

```csharp
// Bad: User class handles saving too
class User { public void SaveToDb() { ... } }

// Good: Delegate responsibility
class UserRepository { public void Save(User u) { ... } }
```

## 2. Open/Closed Principle (OCP)
Use inheritance or interfaces to extend behavior without modifying existing code.

```csharp
// Use polymorphism
public abstract class Shape { public abstract double Area(); }
public class Circle : Shape { ... }
public class Rectangle : Shape { ... }
// Adding Triangle doesn't change Shape or existing calculators
```

## 3. Liskov Substitution Principle (LSP)
If `Dog` is an `Animal`, code using `Animal` should work with `Dog` without knowing it.
Avoid throwing `NotImplementedException` in overrides.

## 4. Interface Segregation Principle (ISP)
Break large interfaces into smaller, specific ones.

```csharp
// Bad
interface IWorker { void Work(); void Eat(); }

// Good
interface IWork { void Work(); }
interface IFeed { void Eat(); }

class Robot : IWork { public void Work() { ... } } // Robots don't eat
```

## 5. Dependency Inversion Principle (DIP)
High-level modules should not depend on low-level modules. Both should depend on abstractions (interfaces).

```csharp
// Bad
class Service { 
    private Logger _logger = new Logger(); // Hard dependency
}

// Good
class Service { 
    private ILogger _logger;
    public Service(ILogger logger) { _logger = logger; }
}
```
