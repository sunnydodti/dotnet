# Dependency Injection (DI) & Inversion of Control (IoC)

[Back to Index](README.md)

## Concepts

- **Inversion of Control (IoC)**: Design principle where the control of object creation and flow is inverted (transferred) to a container or framework.
- **Dependency Injection (DI)**: A pattern to implement IoC. Dependencies are "injected" into a class rather than created by the class itself.

## Benefits
- Decoupling of code.
- Testability (easy Mocking).
- Maintainability.

## Service Lifetimes in ASP.NET Core

Understanding the lifetime of injected services is crucial.

| Lifetime | Created... | Use Case |
|----------|------------|----------|
| **Transient** | **Every time** it is requested. | Lightweight, stateless services. |
| **Scoped** | **Once per client request** (HTTP request). | Database Contexts (DbContext), User session data. |
| **Singleton** | **Once** for the application lifetime. | Caching, Config services. Be careful with thread safety. |

## Implementation in .NET Core

Configured in `Program.cs`.

```csharp
var builder = WebApplication.CreateBuilder(args);

// Register Services
builder.Services.AddTransient<IEmailService, EmailService>(); // New instance every time
builder.Services.AddScoped<IOrderService, OrderService>();    // Shared within HTTP request
builder.Services.AddSingleton<ICacheService, CacheService>(); // Shared globally

var app = builder.Build();
```

## Constructor Injection (Standard)

```csharp
public class Controller {
    private readonly IService _service;
    
    // Container automatically provides the implementation
    public Controller(IService service) {
        _service = service;
    }
}
```
