# Memory Management & Garbage Collection (GC)

[Back to Index](README.md)

## How GC Works in .NET
The Garbage Collector (GC) manages the allocation and release of memory for your application.
- **Managed Heap**: Where reference types are allocated.
- **Generations**: GC optimizes performance by dividing objects into three generations:
    - **Gen 0**: Short-lived objects (e.g., local variables). Collected frequently.
    - **Gen 1**: Buffer between Gen 0 and Gen 2.
    - **Gen 2**: Long-lived objects (e.g., static data, singletons). Collected infrequently (expensive).

## Garbage Collection Phases
1.  **Marking**: Identifies which objects are still reachable (live).
2.  **Relocating**: Updates references to objects that will be compacted.
3.  **Compacting**: Moves survived objects to contiguous memory to free up space (prevents fragmentation).

## Unmanaged Resources & IDisposable
The GC knows nothing about **unmanaged resources** (File handles, Database connections, Network sockets). You must release them manually.

### `IDisposable` Interface
Implement this interface to release unmanaged resources deterministically.

```csharp
public class FileHandler : IDisposable {
    private bool _disposed = false;
    private FileStream _stream;

    public void Dispose() {
        Dispose(true);
        GC.SuppressFinalize(this); // Tell GC not to call the destructor
    }

    protected virtual void Dispose(bool disposing) {
        if (!_disposed) {
            if (disposing) {
                // Free managed resources
                _stream?.Dispose();
            }
            // Free unmanaged resources here
            _disposed = true;
        }
    }
    
    // Finalizer (Destructor) - safety net
    ~FileHandler() {
        Dispose(false);
    }
}
```

## `using` Statement
Syntactic sugar for `try-finally` blocks to ensure `Dispose()` is called automatically.

```csharp
using (var stream = new FileStream("file.txt", FileMode.Open)) {
    // Read file
} // stream.Dispose() calling automatically here
```

Modern Syntax (C# 8.0+):
```csharp
using var stream = new FileStream("file.txt", FileMode.Open);
// Disposed at end of scope
```
