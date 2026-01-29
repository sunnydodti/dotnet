# ASP.NET Core Fundamentals

[Back to Index](README.md)

## Middleware
Software components assembled into an application pipeline to handle requests and responses.
- Executed sequentially.
- Can pass specific requests to the next middleware or short-circuit.

```csharp
var app = builder.Build();

// Order matters!
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthentication(); // Who are you?
app.UseAuthorization();  // What can you do?

app.MapControllers();
```

## Filters
Code that runs before or after specific stages in the request processing pipeline (Controller level).
- **Types**: Authorization, Resource, Action, Exception, Result.
- **Use Case**: Global implementation of validation, caching, or logging.

## Data Binding & Validation
- **Model Binding**: Mapping HTTP request data (query string, body, headers) to action method parameters.
- **Data Annotations**: Attributes for validation.
    ```csharp
    public class UserDto {
        [Required]
        [EmailAddress]
        public string Email { get; set; }
    }
    ```

## Routing
- **Attribute Routing**: Defining routes directly on controllers/actions. Preferred for APIs.
    ```csharp
    [Route("api/[controller]")]
    [ApiController]
    public class UsersController : ControllerBase {
        [HttpGet("{id}")]
        public IActionResult Get(int id) { ... }
    }
    ```

## Exception Handling
- **Global Exception Handler**: Use Middleware to catch exceptions globally and return standardized error responses.
    ```csharp
    app.UseExceptionHandler("/error"); // Points to an error controller
    ```
- **Developer Exception Page**: `app.UseDeveloperExceptionPage()` (Dev env only).

## Authentication (AuthN) & Authorization (AuthZ)
- **Authentication**: Verifying identity (Who are you?).
    - **JWT (JSON Web Token)**: Stateless. Client sends token in `Authorization: Bearer <token>` header.
    - **OAuth2 / OIDC**: Standard for delegated access (e.g., "Log in with Google").
- **Authorization**: Verifying access (What can you do?).
    - **Role-based**: `[Authorize(Roles = "Admin")]`.
    - **Policy-based**: flexible rules using Requirements and Handlers.

## Performance Tuning
1.  **Caching**:
    - **In-Memory**: `IMemoryCache` (Single server).
    - **Distributed**: Redis/SQL Server (Multi-server).
2.  **Async I/O**: Use `async`/`await` for all DB and Network calls to free up threads.
3.  **DB Connection Pooling**: Enabled by default in ADO.NET/EF Core. Reuses connections to save overhead. Ensure connections are disposed (closed) returns them to pool.
