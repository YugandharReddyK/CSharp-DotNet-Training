# Day 20: Middleware & Filters

## Training Session (1 hour)

### Session Objectives
- Understand middleware pipeline and execution order
- Create custom middleware components
- Master built-in middleware
- Learn action filters, exception filters, and result filters
- Understand filter ordering and scope
- Apply filters for cross-cutting concerns

---

## Part 1: Understanding Middleware (12 minutes)

### What is Middleware?

**Middleware** = Components that form a pipeline to process HTTP requests and responses

```
Request →  [Middleware 1] → [Middleware 2] → [Middleware 3] → Endpoint
Response ← [Middleware 1] ← [Middleware 2] ← [Middleware 3] ← 
```

Each middleware can:
- Process the request before passing to next middleware
- Process the response after next middleware completes
- Short-circuit the pipeline (stop further processing)

### Middleware Pipeline in Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();

var app = builder.Build();

// ORDER MATTERS! This is the middleware pipeline
app.UseHttpsRedirection();    // 1. Redirect HTTP → HTTPS
app.UseStaticFiles();         // 2. Serve static files
app.UseRouting();             // 3. Route matching
app.UseAuthentication();      // 4. Who are you?
app.UseAuthorization();       // 5. Can you access this?
app.UseCors();                // 6. CORS headers
app.MapControllers();         // 7. Execute endpoints

app.Run();
```

### Built-in Middleware

```csharp
// Development tools
app.UseDeveloperExceptionPage();  // Detailed error pages
app.UseSwagger();
app.UseSwaggerUI();

// Security
app.UseHttpsRedirection();
app.UseHsts();  // HTTP Strict Transport Security
app.UseAuthentication();
app.UseAuthorization();
app.UseCors();

// Performance
app.UseResponseCompression();
app.UseResponseCaching();

// Static files & routing
app.UseStaticFiles();
app.UseRouting();

// Custom endpoints
app.UseEndpoints(endpoints =>
{
    endpoints.MapControllers();
    endpoints.MapHealthChecks("/health");
});
```

---

## Part 2: Creating Custom Middleware (15 minutes)

### Method 1: Inline Middleware with Use()

```csharp
// Simple request logging
app.Use(async (context, next) =>
{
    // Before next middleware
    Console.WriteLine($"Request: {context.Request.Method} {context.Request.Path}");
    var startTime = DateTime.UtcNow;
    
    await next();  // Call next middleware
    
    // After next middleware
    var duration = DateTime.UtcNow - startTime;
    Console.WriteLine($"Response: {context.Response.StatusCode} ({duration.TotalMilliseconds}ms)");
});
```

### Method 2: Custom Middleware Class

```csharp
// RequestTimingMiddleware.cs
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(
        RequestDelegate next, 
        ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();
        
        try
        {
            await _next(context);  // Continue pipeline
        }
        finally
        {
            stopwatch.Stop();
            _logger.LogInformation(
                "Request {Method} {Path} completed in {Duration}ms with status {StatusCode}",
                context.Request.Method,
                context.Request.Path,
                stopwatch.ElapsedMilliseconds,
                context.Response.StatusCode
            );
        }
    }
}

// Extension method for easy registration
public static class RequestTimingMiddlewareExtensions
{
    public static IApplicationBuilder UseRequestTiming(
        this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<RequestTimingMiddleware>();
    }
}

// Program.cs
app.UseRequestTiming();
```

### Request/Response Modification Middleware

```csharp
public class ApiKeyMiddleware
{
    private readonly RequestDelegate _next;
    private readonly string _apiKey;

    public ApiKeyMiddleware(RequestDelegate next, IConfiguration config)
    {
        _next = next;
        _apiKey = config["ApiKey"] ?? "secret-key";
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Check API key in header
        if (!context.Request.Headers.TryGetValue("X-API-Key", out var extractedKey))
        {
            context.Response.StatusCode = 401;
            await context.Response.WriteAsync("API Key missing");
            return;  // Short-circuit pipeline
        }

        if (!_apiKey.Equals(extractedKey))
        {
            context.Response.StatusCode = 403;
            await context.Response.WriteAsync("Invalid API Key");
            return;
        }

        await _next(context);  // Continue if valid
    }
}
```

### Response Modification Middleware

```csharp
public class CustomHeaderMiddleware
{
    private readonly RequestDelegate _next;

    public CustomHeaderMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Add custom headers to response
        context.Response.OnStarting(() =>
        {
            context.Response.Headers.Add("X-Powered-By", "ASP.NET Core");
            context.Response.Headers.Add("X-Request-ID", Guid.NewGuid().ToString());
            return Task.CompletedTask;
        });

        await _next(context);
    }
}
```

---

## Part 3: Action Filters (15 minutes)

### What are Filters?

**Filters** = Run code before/after specific stages in request processing

```
Request → Middleware → [Filter Pipeline] → Action Method → [Filter Pipeline] → Response

Filter Order:
1. Authorization Filters
2. Resource Filters
3. Action Filters
4. Exception Filters
5. Result Filters
```

### Action Filters - Log Action Execution

```csharp
using Microsoft.AspNetCore.Mvc.Filters;

// Synchronous action filter
public class LogActionFilter : IActionFilter
{
    private readonly ILogger<LogActionFilter> _logger;

    public LogActionFilter(ILogger<LogActionFilter> logger)
    {
        _logger = logger;
    }

    // Before action executes
    public void OnActionExecuting(ActionExecutingContext context)
    {
        _logger.LogInformation(
            "Executing action {Action} with arguments: {Args}",
            context.ActionDescriptor.DisplayName,
            string.Join(", ", context.ActionArguments.Select(a => $"{a.Key}={a.Value}"))
        );
    }

    // After action executes
    public void OnActionExecuted(ActionExecutedContext context)
    {
        if (context.Exception != null)
        {
            _logger.LogError(context.Exception, "Action failed");
        }
        else
        {
            _logger.LogInformation(
                "Action {Action} completed successfully",
                context.ActionDescriptor.DisplayName
            );
        }
    }
}

// Asynchronous action filter (preferred)
public class AsyncLogActionFilter : IAsyncActionFilter
{
    private readonly ILogger<AsyncLogActionFilter> _logger;

    public AsyncLogActionFilter(ILogger<AsyncLogActionFilter> logger)
    {
        _logger = logger;
    }

    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        // Before action
        _logger.LogInformation("Before action: {Action}", 
            context.ActionDescriptor.DisplayName);
        
        var stopwatch = Stopwatch.StartNew();
        
        var resultContext = await next();  // Execute action
        
        stopwatch.Stop();
        
        // After action
        _logger.LogInformation("After action: {Action} - {Duration}ms",
            context.ActionDescriptor.DisplayName,
            stopwatch.ElapsedMilliseconds);
    }
}
```

### Validation Filter

```csharp
public class ValidateModelFilter : IActionFilter
{
    public void OnActionExecuting(ActionExecutingContext context)
    {
        if (!context.ModelState.IsValid)
        {
            context.Result = new BadRequestObjectResult(context.ModelState);
            // Short-circuit - action won't execute
        }
    }

    public void OnActionExecuted(ActionExecutedContext context) { }
}
```

### Using Filters

```csharp
// OPTION 1: Global registration (applies to all actions)
builder.Services.AddControllers(options =>
{
    options.Filters.Add<LogActionFilter>();
    options.Filters.Add<ValidateModelFilter>();
});

// OPTION 2: Controller level
[ServiceFilter(typeof(LogActionFilter))]
public class ProductsController : ControllerBase
{
    // Filter applies to all actions
}

// OPTION 3: Action level
[HttpPost]
[ServiceFilter(typeof(ValidateModelFilter))]
public async Task<ActionResult<Product>> Create(Product product)
{
    // Filter applies only to this action
}

// OPTION 4: Attribute filter (no DI)
public class CustomHeaderAttribute : ActionFilterAttribute
{
    public override void OnActionExecuted(ActionExecutedContext context)
    {
        context.HttpContext.Response.Headers.Add("X-Custom", "Value");
    }
}

[HttpGet]
[CustomHeader]
public ActionResult Get() => Ok();
```

---

## Part 4: Exception & Result Filters (12 minutes)

### Exception Filters

```csharp
public class GlobalExceptionFilter : IExceptionFilter
{
    private readonly ILogger<GlobalExceptionFilter> _logger;

    public GlobalExceptionFilter(ILogger<GlobalExceptionFilter> logger)
    {
        _logger = logger;
    }

    public void OnException(ExceptionContext context)
    {
        _logger.LogError(context.Exception, "Unhandled exception occurred");

        var response = new
        {
            error = context.Exception.Message,
            type = context.Exception.GetType().Name,
            stackTrace = context.Exception.StackTrace
        };

        context.Result = new ObjectResult(response)
        {
            StatusCode = context.Exception switch
            {
                NotFoundException => 404,
                ValidationException => 400,
                UnauthorizedAccessException => 401,
                _ => 500
            }
        };

        context.ExceptionHandled = true;  // Prevent further exception processing
    }
}

// Custom exceptions
public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message) { }
}

public class ValidationException : Exception
{
    public ValidationException(string message) : base(message) { }
}

// Register globally
builder.Services.AddControllers(options =>
{
    options.Filters.Add<GlobalExceptionFilter>();
});
```

### Async Exception Filter

```csharp
public class AsyncExceptionFilter : IAsyncExceptionFilter
{
    private readonly ILogger<AsyncExceptionFilter> _logger;

    public AsyncExceptionFilter(ILogger<AsyncExceptionFilter> logger)
    {
        _logger = logger;
    }

    public async Task OnExceptionAsync(ExceptionContext context)
    {
        _logger.LogError(context.Exception, "Exception in {Path}",
            context.HttpContext.Request.Path);

        // Could log to external service
        await LogToExternalServiceAsync(context.Exception);

        var problemDetails = new ProblemDetails
        {
            Status = StatusCodes.Status500InternalServerError,
            Title = "An error occurred",
            Detail = context.Exception.Message,
            Instance = context.HttpContext.Request.Path
        };

        context.Result = new ObjectResult(problemDetails)
        {
            StatusCode = 500
        };

        context.ExceptionHandled = true;
    }

    private async Task LogToExternalServiceAsync(Exception ex)
    {
        // Simulate logging to external service
        await Task.Delay(10);
    }
}
```

### Result Filters

```csharp
// Modify response before it's written
public class AddVersionHeaderFilter : IResultFilter
{
    public void OnResultExecuting(ResultExecutingContext context)
    {
        // Before result is executed
        context.HttpContext.Response.Headers.Add("X-API-Version", "1.0");
        
        if (context.Result is ObjectResult objectResult)
        {
            // Could wrap the response
            objectResult.Value = new
            {
                data = objectResult.Value,
                timestamp = DateTime.UtcNow,
                version = "1.0"
            };
        }
    }

    public void OnResultExecuted(ResultExecutedContext context)
    {
        // After result is executed (response sent)
    }
}

// Async result filter
public class CacheResultFilter : IAsyncResultFilter
{
    public async Task OnResultExecutionAsync(
        ResultExecutingContext context,
        ResultExecutionDelegate next)
    {
        // Before result
        var cacheKey = context.HttpContext.Request.Path.ToString();
        
        // Check cache...
        
        await next();  // Execute result
        
        // After result - could cache the response
    }
}
```

---

## Part 5: Filter Ordering & Best Practices (6 minutes)

### Filter Execution Order

```
Request
  ↓
Authorization Filters
  ↓
Resource Filters (before)
  ↓
Action Filters (before)
  ↓
→ ACTION METHOD EXECUTES ←
  ↓
Action Filters (after)
  ↓
Exception Filters (if exception)
  ↓
Result Filters (before)
  ↓
→ RESULT EXECUTION ←
  ↓
Result Filters (after)
  ↓
Resource Filters (after)
  ↓
Response
```

### Controlling Filter Order

```csharp
// Order property (lower runs first)
[ServiceFilter(typeof(LogActionFilter), Order = 1)]
[ServiceFilter(typeof(ValidateModelFilter), Order = 2)]
public class ProductsController : ControllerBase { }

// Scoped filters
builder.Services.AddControllers(options =>
{
    // Global scope - applies to all controllers
    options.Filters.Add<GlobalExceptionFilter>(order: 1);
    options.Filters.Add<LogActionFilter>(order: 2);
});

// Controller scope
[ServiceFilter(typeof(AuthenticationFilter))]
public class SecureController : ControllerBase
{
    // Action scope
    [ServiceFilter(typeof(RateLimitFilter))]
    public ActionResult SensitiveAction() => Ok();
}
```

### Best Practices

```csharp
// ✅ DO: Use filters for cross-cutting concerns
// - Logging
// - Validation
// - Error handling
// - Caching
// - Performance monitoring

// ✅ DO: Use async filters for I/O operations
public class AsyncValidationFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        await ValidateWithDatabaseAsync();  // I/O operation
        await next();
    }
}

// ✅ DO: Register filters with DI for testability
builder.Services.AddScoped<LogActionFilter>();
builder.Services.AddControllers(options =>
{
    options.Filters.Add<LogActionFilter>();
});

// ❌ DON'T: Put business logic in filters
// Keep filters focused on infrastructure concerns

// ❌ DON'T: Use filters for operations that should be in action
// Use middleware for request/response pipeline modifications
```

### Middleware vs Filters - When to Use What?

```csharp
// USE MIDDLEWARE when:
// - Applies to ALL requests (not just MVC)
// - Early in pipeline (before routing)
// - Request/response transformation
// Examples: Authentication, CORS, compression

// USE FILTERS when:
// - Applies to specific controllers/actions
// - Access to MVC context (ModelState, ActionArguments)
// - Action-level concerns
// Examples: Validation, action logging, result formatting
```

### Real-World Example

```csharp
// Combine middleware and filters
public class ApiLoggingMiddleware
{
    private readonly RequestDelegate _next;
    
    public async Task InvokeAsync(HttpContext context)
    {
        // Log ALL HTTP requests
        Log.Information("HTTP {Method} {Path}", 
            context.Request.Method, context.Request.Path);
        await _next(context);
    }
}

public class ActionAuditFilter : IAsyncActionFilter
{
    private readonly IAuditService _auditService;
    
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        // Audit specific business actions
        var user = context.HttpContext.User.Identity?.Name;
        var action = context.ActionDescriptor.DisplayName;
        
        await _auditService.LogActionAsync(user, action);
        await next();
    }
}
```

---

## Key Takeaways

1. **Middleware** processes all HTTP requests in a pipeline, order matters
2. **Custom middleware** using `RequestDelegate` and `InvokeAsync`
3. **Filters** run within MVC pipeline for controller/action-specific logic
4. **Action filters** execute before/after action methods
5. **Exception filters** centralize error handling
6. **Result filters** modify responses before they're sent
7. **Filter order** controlled by Order property and scope
8. Use **middleware** for HTTP-level concerns, **filters** for MVC concerns

---

## Comparison to Other Frameworks

### Python Flask/Django
```python
# Flask - middleware/decorators
@app.before_request
def log_request():
    print(f"Request: {request.method} {request.path}")

@app.route('/products')
@require_auth  # Similar to filter attribute
def get_products():
    return products
```

### Java Spring
```java
// HandlerInterceptor (similar to filters)
public class LoggingInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, 
                            HttpServletResponse response, 
                            Object handler) {
        // Before action
        return true;
    }
}

// Filter (similar to middleware)
@Component
public class RequestFilter implements Filter {
    public void doFilter(ServletRequest request, 
                        ServletResponse response, 
                        FilterChain chain) {
        // Process request
        chain.doFilter(request, response);
    }
}
```

---

## Next Session Preview
Tomorrow: **Dependency Injection** - DI fundamentals, service lifetimes (Transient, Scoped, Singleton), registration patterns, and the options pattern
