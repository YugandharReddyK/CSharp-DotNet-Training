# Day 20: Practice Exercises

## Exercise 1: Custom Middleware Pipeline (90 minutes)

Build a comprehensive middleware pipeline with logging, rate limiting, and request validation.

### Requirements

Create multiple custom middleware components that work together in a processing pipeline.

### TODO: Middleware/RequestLoggingMiddleware.cs

```csharp
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestLoggingMiddleware> _logger;
    
    public RequestLoggingMiddleware(RequestDelegate next, ILogger<RequestLoggingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        // TODO:
        // 1. Generate request ID (GUID)
        // 2. Log request details: Method, Path, QueryString, Headers
        // 3. Start stopwatch
        // 4. Call next middleware
        // 5. Stop stopwatch
        // 6. Log response details: StatusCode, Duration, ContentType
        // 7. Add custom headers: X-Request-ID, X-Processing-Time
        
        var requestId = Guid.NewGuid().ToString();
        context.Items["RequestId"] = requestId;
        
        throw new NotImplementedException();
    }
}
```

### TODO: Middleware/RateLimitingMiddleware.cs

```csharp
public class RateLimitingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RateLimitingMiddleware> _logger;
    private static readonly Dictionary<string, ClientRateLimit> _clientLimits = new();
    private static readonly SemaphoreSlim _lock = new(1, 1);
    
    public RateLimitingMiddleware(RequestDelegate next, ILogger<RateLimitingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        // TODO:
        // 1. Get client identifier (IP address or API key)
        // 2. Check rate limit for client (e.g., 100 requests per minute)
        // 3. If limit exceeded:
        //    - Set status code 429 (Too Many Requests)
        //    - Add Retry-After header
        //    - Return error response
        // 4. Update request count for client
        // 5. Call next middleware
        // 6. Clean up old entries periodically
        
        throw new NotImplementedException();
    }
    
    private string GetClientIdentifier(HttpContext context)
    {
        // Try API key first, fallback to IP
        throw new NotImplementedException();
    }
    
    private class ClientRateLimit
    {
        public int RequestCount { get; set; }
        public DateTime WindowStart { get; set; }
        public DateTime LastRequest { get; set; }
    }
}
```

### TODO: Middleware/RequestValidationMiddleware.cs

```csharp
public class RequestValidationMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestValidationMiddleware> _logger;
    
    public RequestValidationMiddleware(RequestDelegate next, ILogger<RequestValidationMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        // TODO:
        // 1. Validate request size (max 1MB for non-multipart)
        // 2. Validate Content-Type header for POST/PUT
        // 3. Check for required headers (Accept, Content-Type)
        // 4. Validate query string parameters (no SQL injection patterns)
        // 5. Sanitize input if needed
        // 6. Return 400 Bad Request if validation fails
        // 7. Call next middleware
        
        throw new NotImplementedException();
    }
}
```

### TODO: Middleware/CorrelationIdMiddleware.cs

```csharp
public class CorrelationIdMiddleware
{
    private readonly RequestDelegate _next;
    private const string CorrelationIdHeader = "X-Correlation-ID";
    
    public CorrelationIdMiddleware(RequestDelegate next)
    {
        _next = next;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        // TODO:
        // 1. Check if request has X-Correlation-ID header
        // 2. If not, generate new GUID
        // 3. Store in context.Items
        // 4. Add to response headers
        // 5. Use in all logging (inject into ILogger scope)
        // 6. Call next middleware
        
        throw new NotImplementedException();
    }
}
```

### TODO: Middleware/ExceptionHandlingMiddleware.cs

```csharp
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;
    private readonly IHostEnvironment _env;
    
    public ExceptionHandlingMiddleware(
        RequestDelegate next, 
        ILogger<ExceptionHandlingMiddleware> logger,
        IHostEnvironment env)
    {
        _next = next;
        _logger = logger;
        _env = env;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            // TODO:
            // 1. Log exception with correlation ID
            // 2. Determine appropriate status code based on exception type
            // 3. Create error response
            // 4. In development: include stack trace
            // 5. In production: return generic error message
            // 6. Set response content type to application/json
            // 7. Write error response
            
            throw new NotImplementedException();
        }
    }
    
    private (int statusCode, string message) GetErrorDetails(Exception ex)
    {
        return ex switch
        {
            ValidationException => (400, ex.Message),
            UnauthorizedAccessException => (401, "Unauthorized"),
            KeyNotFoundException => (404, "Resource not found"),
            InvalidOperationException => (409, ex.Message),
            _ => (500, "An error occurred processing your request")
        };
    }
}
```

### TODO: Configure Middleware Pipeline

```csharp
// Program.cs
var app = builder.Build();

// TODO: Add middleware in correct order
// 1. Exception handling (first to catch all exceptions)
// 2. Correlation ID
// 3. Request logging
// 4. Rate limiting
// 5. Request validation
// 6. Authentication
// 7. Authorization
// 8. Endpoint routing

app.UseMiddleware<ExceptionHandlingMiddleware>();
// Add remaining middleware...

app.MapControllers();
app.Run();
```

### Extension Methods

```csharp
public static class MiddlewareExtensions
{
    public static IApplicationBuilder UseRequestLogging(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<RequestLoggingMiddleware>();
    }
    
    public static IApplicationBuilder UseRateLimiting(this IApplicationBuilder builder)
    {
        return builder.UseMiddleware<RateLimitingMiddleware>();
    }
    
    // TODO: Add extension methods for other middleware
}
```

### Test Cases

```http
### Normal request (should work)
GET http://localhost:5000/api/products
Accept: application/json

### Check correlation ID in response headers
GET http://localhost:5000/api/products
X-Correlation-ID: test-correlation-123

### Exceed rate limit (send 101 requests quickly)
GET http://localhost:5000/api/products

### Invalid Content-Type
POST http://localhost:5000/api/products
Content-Type: text/plain

### Request too large (> 1MB)
POST http://localhost:5000/api/products
Content-Type: application/json
[... large payload ...]
```

### Expected Behavior

1. All requests have correlation IDs
2. Requests are logged with timing information
3. Rate limiting returns 429 after exceeding limit
4. Invalid requests return 400 with details
5. Exceptions are handled gracefully
6. Response headers include custom headers

### Bonus Challenges

1. Implement sliding window rate limiting
2. Add distributed rate limiting with Redis
3. Create request/response body logging (for audit)
4. Implement request throttling based on endpoint
5. Add geolocation-based access control

---

## Exercise 2: Action Filters (90 minutes)

Create custom action filters for cross-cutting concerns.

### Requirements

Implement filters for validation, caching, logging, and performance monitoring.

### TODO: Filters/ValidateModelAttribute.cs

```csharp
public class ValidateModelAttribute : ActionFilterAttribute
{
    public override void OnActionExecuting(ActionExecutingContext context)
    {
        // TODO:
        // 1. Check if ModelState.IsValid
        // 2. If not valid:
        //    - Collect all error messages
        //    - Create ValidationProblemDetails
        //    - Set context.Result to BadRequest with details
        // 3. Call base method
        
        throw new NotImplementedException();
    }
}
```

### TODO: Filters/CacheAttribute.cs

```csharp
public class CacheAttribute : ActionFilterAttribute
{
    private readonly int _durationSeconds;
    private static readonly Dictionary<string, CachedResponse> _cache = new();
    private static readonly SemaphoreSlim _lock = new(1, 1);
    
    public CacheAttribute(int durationSeconds = 60)
    {
        _durationSeconds = durationSeconds;
    }
    
    public override async Task OnActionExecutionAsync(
        ActionExecutingContext context, 
        ActionExecutionDelegate next)
    {
        // TODO:
        // 1. Generate cache key from request (path + query string)
        // 2. Check if response is cached and not expired
        // 3. If cached, return cached response
        // 4. Otherwise, execute action
        // 5. Cache the response with expiration
        // 6. Add cache headers (Cache-Control, ETag)
        
        throw new NotImplementedException();
    }
    
    private string GenerateCacheKey(ActionExecutingContext context)
    {
        // Include path, query string, and user identity
        throw new NotImplementedException();
    }
    
    private class CachedResponse
    {
        public object? Value { get; set; }
        public DateTime ExpiresAt { get; set; }
        public string ETag { get; set; } = string.Empty;
    }
}
```

### TODO: Filters/LogExecutionTimeAttribute.cs

```csharp
public class LogExecutionTimeAttribute : ActionFilterAttribute
{
    private readonly ILogger<LogExecutionTimeAttribute> _logger;
    private readonly int _warningThresholdMs;
    
    public LogExecutionTimeAttribute(int warningThresholdMs = 1000)
    {
        _warningThresholdMs = warningThresholdMs;
    }
    
    public override async Task OnActionExecutionAsync(
        ActionExecutingContext context, 
        ActionExecutionDelegate next)
    {
        // TODO:
        // 1. Start stopwatch
        // 2. Execute action
        // 3. Stop stopwatch
        // 4. Log execution time
        // 5. If time > threshold, log warning
        // 6. Add X-Execution-Time header to response
        
        throw new NotImplementedException();
    }
}
```

### TODO: Filters/RequireHttpsAttribute.cs

```csharp
public class RequireHttpsAttribute : ActionFilterAttribute
{
    public override void OnActionExecuting(ActionExecutingContext context)
    {
        // TODO:
        // 1. Check if request is HTTPS
        // 2. If not and in production:
        //    - Return 403 Forbidden or redirect to HTTPS
        // 3. In development, allow HTTP
        
        throw new NotImplementedException();
    }
}
```

### TODO: Filters/AuditActionAttribute.cs

```csharp
public class AuditActionAttribute : ActionFilterAttribute
{
    private readonly IAuditService _auditService;
    
    public AuditActionAttribute(IAuditService auditService)
    {
        _auditService = auditService;
    }
    
    public override async Task OnActionExecutionAsync(
        ActionExecutingContext context, 
        ActionExecutionDelegate next)
    {
        // TODO: Before action
        // 1. Capture request details (user, action, parameters)
        // 2. Record start time
        
        var executedContext = await next();
        
        // TODO: After action
        // 3. Capture response details (status, duration)
        // 4. Log to audit service
        // 5. Include any exceptions that occurred
        
        throw new NotImplementedException();
    }
}

public interface IAuditService
{
    Task LogAsync(AuditEntry entry);
}

public class AuditEntry
{
    public DateTime Timestamp { get; set; }
    public string User { get; set; } = string.Empty;
    public string Action { get; set; } = string.Empty;
    public string Controller { get; set; } = string.Empty;
    public Dictionary<string, object?> Parameters { get; set; } = new();
    public int StatusCode { get; set; }
    public long DurationMs { get; set; }
    public string? Exception { get; set; }
}
```

### TODO: Use Filters in Controller

```csharp
[ApiController]
[Route("api/[controller]")]
[ValidateModel] // Apply to all actions
[LogExecutionTime(500)] // Warn if actions take > 500ms
public class ProductsController : ControllerBase
{
    [HttpGet]
    [Cache(60)] // Cache for 60 seconds
    public ActionResult<IEnumerable<Product>> GetAll()
    {
        // Return products
        throw new NotImplementedException();
    }
    
    [HttpGet("{id}")]
    [Cache(120)]
    public ActionResult<Product> GetById(int id)
    {
        // Return product
        throw new NotImplementedException();
    }
    
    [HttpPost]
    [RequireHttps]
    [Audit] // Audit this action
    public ActionResult<Product> Create(CreateProductDto dto)
    {
        // Create product
        throw new NotImplementedException();
    }
    
    [HttpDelete("{id}")]
    [RequireHttps]
    [Audit]
    [Authorize(Roles = "Admin")]
    public ActionResult Delete(int id)
    {
        // Delete product
        throw new NotImplementedException();
    }
}
```

### Expected Behavior

1. Invalid model returns 400 with validation details
2. Repeated GET requests return cached responses
3. Slow actions log warnings
4. Non-HTTPS requests are rejected in production
5. Sensitive actions are audited

### Bonus Challenges

1. Implement cache invalidation on POST/PUT/DELETE
2. Add conditional caching (If-None-Match)
3. Create filter for request compression
4. Implement automatic retry filter
5. Add circuit breaker filter

---

## Exercise 3: Exception Filters (75 minutes)

Create custom exception filters for different types of errors.

### Requirements

Implement specialized exception handling for various exception types.

### TODO: Filters/GlobalExceptionFilter.cs

```csharp
public class GlobalExceptionFilter : IExceptionFilter
{
    private readonly ILogger<GlobalExceptionFilter> _logger;
    private readonly IHostEnvironment _env;
    
    public GlobalExceptionFilter(ILogger<GlobalExceptionFilter> logger, IHostEnvironment env)
    {
        _logger = logger;
        _env = env;
    }
    
    public void OnException(ExceptionContext context)
    {
        // TODO:
        // 1. Log exception with details
        // 2. Determine status code based on exception type
        // 3. Create appropriate error response
        // 4. Include stack trace in development
        // 5. Set context.Result
        // 6. Mark exception as handled
        
        throw new NotImplementedException();
    }
    
    private ProblemDetails CreateProblemDetails(Exception exception, HttpContext context)
    {
        // TODO: Create RFC 7807 problem details
        throw new NotImplementedException();
    }
}
```

### TODO: Filters/ValidationExceptionFilter.cs

```csharp
public class ValidationExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        if (context.Exception is not ValidationException validationException)
            return;
        
        // TODO:
        // 1. Extract validation errors
        // 2. Create ValidationProblemDetails
        // 3. Set status code to 400
        // 4. Set context.Result
        // 5. Mark as handled
        
        throw new NotImplementedException();
    }
}

public class ValidationException : Exception
{
    public Dictionary<string, string[]> Errors { get; set; }
    
    public ValidationException(Dictionary<string, string[]> errors)
        : base("One or more validation errors occurred.")
    {
        Errors = errors;
    }
}
```

### TODO: Filters/NotFoundExceptionFilter.cs

```csharp
public class NotFoundExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        if (context.Exception is not NotFoundException notFoundException)
            return;
        
        // TODO:
        // 1. Create 404 response with details
        // 2. Include resource type and identifier
        // 3. Set context.Result
        // 4. Mark as handled
        
        throw new NotImplementedException();
    }
}

public class NotFoundException : Exception
{
    public string ResourceType { get; }
    public object ResourceId { get; }
    
    public NotFoundException(string resourceType, object resourceId)
        : base($"{resourceType} with ID '{resourceId}' was not found.")
    {
        ResourceType = resourceType;
        ResourceId = resourceId;
    }
}
```

### TODO: Filters/BusinessRuleExceptionFilter.cs

```csharp
public class BusinessRuleExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        if (context.Exception is not BusinessRuleException businessException)
            return;
        
        // TODO:
        // 1. Create 422 Unprocessable Entity response
        // 2. Include business rule violation details
        // 3. Provide suggestions for resolution
        // 4. Set context.Result
        // 5. Mark as handled
        
        throw new NotImplementedException();
    }
}

public class BusinessRuleException : Exception
{
    public string RuleCode { get; }
    public Dictionary<string, object> Details { get; }
    
    public BusinessRuleException(string ruleCode, string message, Dictionary<string, object>? details = null)
        : base(message)
    {
        RuleCode = ruleCode;
        Details = details ?? new();
    }
}
```

### TODO: Configure Exception Filters

```csharp
// Program.cs
builder.Services.AddControllers(options =>
{
    // Add exception filters in order (most specific first)
    options.Filters.Add<ValidationExceptionFilter>();
    options.Filters.Add<NotFoundExceptionFilter>();
    options.Filters.Add<BusinessRuleExceptionFilter>();
    options.Filters.Add<GlobalExceptionFilter>(); // Catch-all
});
```

### TODO: Test Exception Scenarios

```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{id}")]
    public ActionResult<Order> GetById(int id)
    {
        // TODO: Throw NotFoundException if not found
        throw new NotFoundException("Order", id);
    }
    
    [HttpPost]
    public ActionResult<Order> Create(CreateOrderDto dto)
    {
        // TODO: Throw ValidationException if invalid
        if (dto.Items.Count == 0)
        {
            throw new ValidationException(new Dictionary<string, string[]>
            {
                { "Items", new[] { "Order must contain at least one item" } }
            });
        }
        
        // TODO: Throw BusinessRuleException if business rule violated
        if (dto.TotalAmount < 10)
        {
            throw new BusinessRuleException(
                "MIN_ORDER_AMOUNT",
                "Order total must be at least $10",
                new Dictionary<string, object>
                {
                    { "MinAmount", 10 },
                    { "CurrentAmount", dto.TotalAmount }
                });
        }
        
        throw new NotImplementedException();
    }
}
```

### Expected Responses

```json
// 404 Not Found
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "Order with ID '123' was not found.",
  "instance": "/api/orders/123"
}

// 400 Validation Error
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Items": ["Order must contain at least one item"]
  }
}

// 422 Business Rule Violation
{
  "type": "BusinessRuleViolation",
  "title": "Business Rule Violated",
  "status": 422,
  "detail": "Order total must be at least $10",
  "ruleCode": "MIN_ORDER_AMOUNT",
  "details": {
    "MinAmount": 10,
    "CurrentAmount": 5.99
  }
}
```

### Bonus Challenges

1. Implement async exception filters
2. Add exception notification system (email/Slack)
3. Create retry logic for transient failures
4. Implement exception grouping and aggregation
5. Add health check based on exception rates

---

## Exercise 4: Result Filters (60 minutes)

Create filters that modify action results.

### Requirements

Implement result filters for response formatting, compression, and transformation.

### TODO: Filters/ResponseFormatterFilter.cs

```csharp
public class ResponseFormatterFilter : IResultFilter
{
    public void OnResultExecuting(ResultExecutingContext context)
    {
        // TODO:
        // 1. Wrap successful responses in standard envelope
        // 2. Add metadata (timestamp, request ID, API version)
        // 3. Transform result object
        
        if (context.Result is ObjectResult objectResult)
        {
            // Wrap in envelope
            throw new NotImplementedException();
        }
    }
    
    public void OnResultExecuted(ResultExecutedContext context)
    {
        // TODO: Post-processing if needed
    }
}

public class ApiResponse<T>
{
    public bool Success { get; set; }
    public T? Data { get; set; }
    public ApiMetadata Metadata { get; set; } = new();
    public List<string> Errors { get; set; } = new();
}

public class ApiMetadata
{
    public DateTime Timestamp { get; set; }
    public string RequestId { get; set; } = string.Empty;
    public string Version { get; set; } = "1.0";
    public int? TotalCount { get; set; }
    public int? PageSize { get; set; }
    public int? CurrentPage { get; set; }
}
```

### TODO: Filters/CompressionFilter.cs

```csharp
public class CompressionFilter : IAsyncResultFilter
{
    public async Task OnResultExecutionAsync(
        ResultExecutingContext context,
        ResultExecutionDelegate next)
    {
        // TODO:
        // 1. Check Accept-Encoding header
        // 2. Determine compression algorithm (gzip, deflate, br)
        // 3. Compress response body if applicable
        // 4. Set Content-Encoding header
        // 5. Update Content-Length header
        
        throw new NotImplementedException();
        
        await next();
    }
}
```

### TODO: Filters/AddHeadersFilter.cs

```csharp
public class AddHeadersFilter : IResultFilter
{
    private readonly Dictionary<string, string> _headers;
    
    public AddHeadersFilter(Dictionary<string, string> headers)
    {
        _headers = headers;
    }
    
    public void OnResultExecuting(ResultExecutingContext context)
    {
        // TODO: Add custom headers to response
        throw new NotImplementedException();
    }
    
    public void OnResultExecuted(ResultExecutedContext context)
    {
    }
}
```

### TODO: Filters/PaginationFilter.cs

```csharp
public class PaginationFilter : IAsyncResultFilter
{
    public async Task OnResultExecutionAsync(
        ResultExecutingContext context,
        ResultExecutionDelegate next)
    {
        // TODO: Before result execution
        // 1. Check if result is IEnumerable
        // 2. Extract pagination parameters from query
        // 3. Apply pagination
        // 4. Add pagination headers (X-Total-Count, Link header with next/prev)
        
        if (context.Result is ObjectResult objectResult 
            && objectResult.Value is IEnumerable<object> items)
        {
            // Apply pagination
            throw new NotImplementedException();
        }
        
        await next();
    }
}
```

### Expected Behavior

```http
### Request
GET http://localhost:5000/api/products?page=1&pageSize=10

### Response
HTTP/1.1 200 OK
X-Request-ID: 123e4567-e89b-12d3-a456-426614174000
X-Total-Count: 50
Link: </api/products?page=2&pageSize=10>; rel="next"
Content-Type: application/json

{
  "success": true,
  "data": [
    { "id": 1, "name": "Product 1" },
    { "id": 2, "name": "Product 2" }
  ],
  "metadata": {
    "timestamp": "2024-03-15T10:30:00Z",
    "requestId": "123e4567-e89b-12d3-a456-426614174000",
    "version": "1.0",
    "totalCount": 50,
    "pageSize": 10,
    "currentPage": 1
  },
  "errors": []
}
```

### Bonus Challenges

1. Implement response caching based on result type
2. Add ETags for conditional requests
3. Create HATEOAS links in responses
4. Implement content negotiation (JSON/XML)
5. Add response time budgets

---

## Exercise 5: Filter Pipeline Order (60 minutes)

Understand and control filter execution order.

### Requirements

Create filters that demonstrate execution order and dependencies.

### TODO: Create Multiple Filters

```csharp
public class FirstActionFilter : IActionFilter, IOrderedFilter
{
    public int Order => 1;
    
    public void OnActionExecuting(ActionExecutingContext context)
    {
        // TODO: Log "FirstActionFilter.OnActionExecuting"
        throw new NotImplementedException();
    }
    
    public void OnActionExecuted(ActionExecutedContext context)
    {
        // TODO: Log "FirstActionFilter.OnActionExecuted"
        throw new NotImplementedException();
    }
}

public class SecondActionFilter : IActionFilter, IOrderedFilter
{
    public int Order => 2;
    
    public void OnActionExecuting(ActionExecutingContext context)
    {
        // TODO: Log "SecondActionFilter.OnActionExecuting"
        throw new NotImplementedException();
    }
    
    public void OnActionExecuted(ActionExecutedContext context)
    {
        // TODO: Log "SecondActionFilter.OnActionExecuted"
        throw new NotImplementedException();
    }
}

// TODO: Create similar filters for Result and Exception filters
```

### TODO: Test Controller

```csharp
[ApiController]
[Route("api/[controller]")]
[FirstActionFilter]
[SecondActionFilter]
public class TestController : ControllerBase
{
    [HttpGet]
    [ThirdActionFilter]
    public ActionResult Get()
    {
        // Log "Action executing"
        return Ok("Success");
    }
}
```

### Expected Execution Order

```
1. FirstActionFilter.OnActionExecuting
2. SecondActionFilter.OnActionExecuting
3. ThirdActionFilter.OnActionExecuting
4. Action executes
5. ThirdActionFilter.OnActionExecuted
6. SecondActionFilter.OnActionExecuted
7. FirstActionFilter.OnActionExecuted
```

### TODO: Create Comprehensive Pipeline

```csharp
// Global filters (apply to all actions)
builder.Services.AddControllers(options =>
{
    options.Filters.Add<ExceptionFilter>(order: 1);
    options.Filters.Add<AuthorizationFilter>(order: 2);
    options.Filters.Add<ResourceFilter>(order: 3);
    options.Filters.Add<ActionFilter>(order: 4);
    options.Filters.Add<ResultFilter>(order: 5);
});
```

### Bonus Challenges

1. Create filter dependency injection
2. Implement conditional filter application
3. Add filter cancellation mechanism
4. Create filter composition pattern
5. Implement filter inheritance hierarchy

---

## Exercise 6: Combined Middleware and Filters (75 minutes)

Build a complete request processing pipeline combining middleware and filters.

### Requirements

Create a production-ready pipeline with all cross-cutting concerns.

### TODO: Complete Implementation

```csharp
// Middleware: Early request processing
app.UseMiddleware<ExceptionHandlingMiddleware>();
app.UseMiddleware<CorrelationIdMiddleware>();
app.UseMiddleware<RequestLoggingMiddleware>();
app.UseMiddleware<RateLimitingMiddleware>();

// Built-in middleware
app.UseAuthentication();
app.UseAuthorization();

// Filters: Action-level processing
builder.Services.AddControllers(options =>
{
    options.Filters.Add<GlobalExceptionFilter>();
    options.Filters.Add<ValidationFilter>();
    options.Filters.Add<LogExecutionTimeFilter>();
    options.Filters.Add<ResponseFormatterFilter>();
});
```

### Test Complete Pipeline

```http
POST http://localhost:5000/api/products
Content-Type: application/json
Authorization: Bearer {{token}}
X-Correlation-ID: test-123

{
  "name": "Test Product",
  "price": 99.99
}
```

### Expected Processing Flow

1. **ExceptionHandlingMiddleware**: Wraps entire request
2. **CorrelationIdMiddleware**: Adds correlation ID
3. **RequestLoggingMiddleware**: Logs request
4. **RateLimitingMiddleware**: Checks rate limit
5. **Authentication**: Validates token
6. **Authorization**: Checks permissions
7. **ValidationFilter**: Validates model
8. **LogExecutionTimeFilter**: Times action
9. **Action executes**
10. **ResponseFormatterFilter**: Formats response
11. **Request logging**: Logs response
12. **Exception handling**: Returns if error

### Bonus Challenges

1. Create middleware/filter performance benchmarks
2. Implement feature flags for conditional processing
3. Add A/B testing capabilities
4. Create request replay functionality
5. Implement distributed tracing

---

## Summary

These exercises cover:
- Custom middleware creation and configuration
- Action filters for cross-cutting concerns
- Exception filters for error handling
- Result filters for response transformation
- Filter execution order and pipeline
- Combined middleware and filter pipelines

Total estimated time: 450 minutes (7.5 hours)
