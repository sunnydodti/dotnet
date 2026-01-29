# Async/Await & Multithreading

[Back to Index](README.md)

## Concepts
- **Multithreading**: Using multiple threads to perform tasks concurrently (CPU-bound work).
- **Asynchronous Programming**: Non-blocking operations (I/O-bound work like HTTP calls, Database queries).

## `async` and `await`
- **`async`**: Marks a method as asynchronous. Enables usage of `await`.
- **`await`**: Pauses the execution of the method until the awaited `Task` completes, without blocking the main thread. Control returns to the caller.

```csharp
public async Task<string> GetDataAsync() {
    using var client = new HttpClient();
    // Thread is freed here while waiting for I/O
    var result = await client.GetStringAsync("https://api.example.com"); 
    return result;
}
```

## `Task` vs `Thread`
- **`Thread`**: A lower-level OS concept. Expensive to create.
- **`Task`**: A higher-level abstraction. Runs on the Thread Pool. More efficient.

## Common Pitfalls
1.  **`async void`**: Avoid using `async void` (except for Event Handlers). It acts as "fire-and-forget" and explicitly crashes the process on exceptions. Use `async Task`.
2.  **Blocking Async**: Avoid `.Result` or `.Wait()`. It causes **deadlocks**, especially in ASP.NET contexts.
    ```csharp
    // Bad
    var data = GetDataAsync().Result; 
    
    // Good
    var data = await GetDataAsync();
    ```

## Parallel Programming (CPU Bound)
Use `Parallel` class or `Task.Run` for computation-heavy tasks.

```csharp
// CPU-bound work on background thread
await Task.Run(() => PerformHeavyCalculation());

// Parallel loop
Parallel.ForEach(items, item => {
    Process(item);
});
```
