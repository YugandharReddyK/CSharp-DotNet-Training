# Day 25: Best Practices & Review

## Training Session (1 hour)

### Session Objectives
- Master RESTful API design principles
- Implement robust error handling patterns
- Apply security best practices
- Optimize API performance
- Review key concepts from the week
- Prepare for real-world API development

---

## Part 1: RESTful Design Principles (12 minutes)

### REST Fundamentals

**REST** (Representational State Transfer) = Architectural style for designing networked applications

```
Core Principles:
1. Resource-based (nouns, not verbs)
2. HTTP methods for operations
3. Stateless communication
4. Standard status codes
5. HATEOAS (optional)
```

### Resource Naming Best Practices

```csharp
// ✅ GOOD: Resource-based URLs (nouns)
GET    /api/products           // Get all products
GET    /api/products/1         // Get product by ID
POST   /api/products           // Create product
PUT    /api/products/1         // Update product
DELETE /api/products/1         // Delete product
GET    /api/products/1/reviews // Get reviews for product

// ❌ BAD: Verb-based URLs
GET    /api/getProducts
GET    /api/getProductById?id=1
POST   /api/createProduct
POST   /api/updateProduct?id=1
POST   /api/deleteProduct?id=1

// ✅ GOOD: Hierarchical relationships
GET    /api/customers/123/orders          // Orders for customer 123
GET    /api/customers/123/orders/456      // Specific order
GET    /api/categories/5/products         // Products in category 5

// ✅ GOOD: Query parameters for filtering/sorting
GET    /api/products?category=electronics&sort=price&order=asc
GET    /api/orders?status=pending&page=2&pageSize=20

// ✅ GOOD: Use plural nouns
GET    /api/products    // ✓
GET    /api/product     // ✗

// ✅ GOOD: Consistent casing (kebab-case or camelCase)
GET    /api/product-categories  // kebab-case
GET    /api/productCategories   // camelCase (less common for URLs)
```

### HTTP Methods Correctly

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    // GET - Retrieve (safe, idempotent)
    [HttpGet]
    public async Task<ActionResult<IEnumerable<Product>>> GetAll()
    {
        var products = await _service.GetAllAsync();
        return Ok(products);  // 200 OK
    }
    
    [HttpGet("{id}")]
    public async Task<ActionResult<Product>> GetById(int id)
    {
        var product = await _service.GetByIdAsync(id);
        return product != null ? Ok(product) : NotFound();  // 200 or 404
    }
    
    // POST - Create (not idempotent)
    [HttpPost]
    public async Task<ActionResult<Product>> Create(Product product)
    {
        var created = await _service.CreateAsync(product);
        return CreatedAtAction(
            nameof(GetById), 
            new { id = created.Id }, 
            created
        );  // 201 Created with Location header
    }
    
    // PUT - Full update (idempotent)
    [HttpPut("{id}")]
    public async Task<ActionResult> Update(int id, Product product)
    {
        var exists = await _service.ExistsAsync(id);
        if (!exists)
            return NotFound();  // 404
        
        await _service.UpdateAsync(id, product);
        return NoContent();  // 204 No Content
    }
    
    // PATCH - Partial update
    [HttpPatch("{id}")]
    public async Task<ActionResult> PartialUpdate(
        int id, 
        JsonPatchDocument<Product> patchDoc)
    {
        var product = await _service.GetByIdAsync(id);
        if (product == null)
            return NotFound();
        
        patchDoc.ApplyTo(product);
        await _service.UpdateAsync(id, product);
        return NoContent();  // 204
    }
    
    // DELETE - Remove (idempotent)
    [HttpDelete("{id}")]
    public async Task<ActionResult> Delete(int id)
    {
        var deleted = await _service.DeleteAsync(id);
        return deleted ? NoContent() : NotFound();  // 204 or 404
    }
}
```

### Status Codes

```csharp
// 2xx - Success
return Ok(data);                              // 200 OK
return Created($"/api/products/{id}", data);  // 201 Created
return CreatedAtAction(nameof(Get), ...);     // 201 Created
return NoContent();                           // 204 No Content
return Accepted();                            // 202 Accepted (async processing)

// 3xx - Redirection
return Redirect("/api/products/new-location"); // 302 Found
return RedirectPermanent("/api/v2/products");  // 301 Moved Permanently

// 4xx - Client Error
return BadRequest("Invalid data");            // 400 Bad Request
return Unauthorized();                        // 401 Unauthorized
return Forbid();                              // 403 Forbidden
return NotFound();                            // 404 Not Found
return Conflict("Already exists");            // 409 Conflict
return UnprocessableEntity(errors);           // 422 Unprocessable Entity

// 5xx - Server Error
return StatusCode(500, "Internal error");     // 500 Internal Server Error
return StatusCode(503, "Service unavailable"); // 503 Service Unavailable
```

### HATEOAS (Hypermedia)

```csharp
// Include links in responses for discoverability
public class ProductDto
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public Dictionary<string, string> Links { get; set; } = new();
}

[HttpGet("{id}")]
public async Task<ActionResult<ProductDto>> GetById(int id)
{
    var product = await _service.GetByIdAsync(id);
    
    if (product == null)
        return NotFound();
    
    var dto = new ProductDto
    {
        Id = product.Id,
        Name = product.Name,
        Price = product.Price,
        Links = new Dictionary<string, string>
        {
            { "self", $"/api/products/{product.Id}" },
            { "update", $"/api/products/{product.Id}" },
            { "delete", $"/api/products/{product.Id}" },
            { "reviews", $"/api/products/{product.Id}/reviews" },
            { "category", $"/api/categories/{product.CategoryId}" }
        }
    };
    
    return Ok(dto);
}
```

---

## Part 2: Error Handling Patterns (15 minutes)

### Global Exception Handler

```csharp
// GlobalExceptionHandler.cs
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> _logger;
    
    public GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    {
        _logger = logger;
    }
    
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        _logger.LogError(exception, "An unhandled exception occurred");
        
        var (statusCode, title) = exception switch
        {
            NotFoundException => (StatusCodes.Status404NotFound, "Not Found"),
            ValidationException => (StatusCodes.Status400BadRequest, "Validation Error"),
            UnauthorizedException => (StatusCodes.Status401Unauthorized, "Unauthorized"),
            ConflictException => (StatusCodes.Status409Conflict, "Conflict"),
            _ => (StatusCodes.Status500InternalServerError, "Internal Server Error")
        };
        
        var problemDetails = new ProblemDetails
        {
            Status = statusCode,
            Title = title,
            Detail = exception.Message,
            Instance = httpContext.Request.Path,
            Type = $"https://httpstatuses.com/{statusCode}"
        };
        
        // Add additional context in development
        if (httpContext.RequestServices.GetService<IWebHostEnvironment>()?.IsDevelopment() == true)
        {
            problemDetails.Extensions["stackTrace"] = exception.StackTrace;
            problemDetails.Extensions["exceptionType"] = exception.GetType().Name;
        }
        
        httpContext.Response.StatusCode = statusCode;
        await httpContext.Response.WriteAsJsonAsync(problemDetails, cancellationToken);
        
        return true;
    }
}

// Program.cs
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();

var app = builder.Build();

app.UseExceptionHandler();  // Use exception handler middleware
app.MapControllers();
app.Run();
```

### Custom Exceptions

```csharp
// Custom exception types
public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message) { }
    
    public NotFoundException(string entity, object key)
        : base($"{entity} with key '{key}' was not found") { }
}

public class ValidationException : Exception
{
    public Dictionary<string, string[]> Errors { get; }
    
    public ValidationException(Dictionary<string, string[]> errors)
        : base("One or more validation errors occurred")
    {
        Errors = errors;
    }
}

public class ConflictException : Exception
{
    public ConflictException(string message) : base(message) { }
}

public class UnauthorizedException : Exception
{
    public UnauthorizedException(string message) : base(message) { }
}

// Usage in service
public class ProductService
{
    public async Task<Product> GetByIdAsync(int id)
    {
        var product = await _repository.GetByIdAsync(id);
        
        if (product == null)
            throw new NotFoundException(nameof(Product), id);
        
        return product;
    }
    
    public async Task<Product> CreateAsync(Product product)
    {
        var exists = await _repository.ExistsByNameAsync(product.Name);
        
        if (exists)
            throw new ConflictException($"Product with name '{product.Name}' already exists");
        
        return await _repository.CreateAsync(product);
    }
}
```

### Validation with FluentValidation

```csharp
// Install package: dotnet add package FluentValidation.AspNetCore

// Validator
using FluentValidation;

public class CreateProductValidator : AbstractValidator<CreateProductDto>
{
    public CreateProductValidator()
    {
        RuleFor(p => p.Name)
            .NotEmpty().WithMessage("Product name is required")
            .Length(1, 100).WithMessage("Name must be between 1 and 100 characters");
        
        RuleFor(p => p.Price)
            .GreaterThan(0).WithMessage("Price must be greater than 0")
            .LessThan(1000000).WithMessage("Price must be less than 1,000,000");
        
        RuleFor(p => p.CategoryId)
            .GreaterThan(0).WithMessage("Category is required");
        
        RuleFor(p => p.Description)
            .MaximumLength(500).WithMessage("Description cannot exceed 500 characters");
    }
}

// Register validators
builder.Services.AddValidatorsFromAssemblyContaining<CreateProductValidator>();

// Validation filter
public class ValidationFilter : IAsyncActionFilter
{
    private readonly IServiceProvider _serviceProvider;
    
    public ValidationFilter(IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
    }
    
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        // Check ModelState (built-in validation)
        if (!context.ModelState.IsValid)
        {
            var errors = context.ModelState
                .Where(e => e.Value?.Errors.Count > 0)
                .ToDictionary(
                    e => e.Key,
                    e => e.Value!.Errors.Select(x => x.ErrorMessage).ToArray()
                );
            
            context.Result = new BadRequestObjectResult(new ValidationProblemDetails(errors));
            return;
        }
        
        await next();
    }
}

// Register filter
builder.Services.AddControllers(options =>
{
    options.Filters.Add<ValidationFilter>();
});
```

### Result Pattern

```csharp
// Result<T> for operation outcomes
public class Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? Error { get; }
    
    private Result(bool isSuccess, T? value, string? error)
    {
        IsSuccess = isSuccess;
        Value = value;
        Error = error;
    }
    
    public static Result<T> Success(T value) => new(true, value, null);
    public static Result<T> Failure(string error) => new(false, default, error);
}

// Service using Result pattern
public class ProductService
{
    public async Task<Result<Product>> CreateAsync(CreateProductDto dto)
    {
        // Validate
        if (string.IsNullOrWhiteSpace(dto.Name))
            return Result<Product>.Failure("Product name is required");
        
        // Check for duplicates
        var exists = await _repository.ExistsByNameAsync(dto.Name);
        if (exists)
            return Result<Product>.Failure($"Product '{dto.Name}' already exists");
        
        // Create
        var product = new Product
        {
            Name = dto.Name,
            Price = dto.Price
        };
        
        var created = await _repository.CreateAsync(product);
        return Result<Product>.Success(created);
    }
}

// Controller using Result pattern
[HttpPost]
public async Task<ActionResult<Product>> Create(CreateProductDto dto)
{
    var result = await _service.CreateAsync(dto);
    
    if (!result.IsSuccess)
        return BadRequest(new { error = result.Error });
    
    return CreatedAtAction(nameof(GetById), new { id = result.Value!.Id }, result.Value);
}
```

---

## Part 3: Security Best Practices (12 minutes)

### Authentication & Authorization

```csharp
// JWT Configuration
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using System.Text;

var builder = WebApplication.CreateBuilder(args);

// Add authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
        };
    });

// Add authorization policies
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => 
        policy.RequireRole("Admin"));
    
    options.AddPolicy("CanEditProducts", policy =>
        policy.RequireClaim("Permission", "Products.Write"));
});

var app = builder.Build();

app.UseAuthentication();  // Must come before UseAuthorization
app.UseAuthorization();
app.MapControllers();
app.Run();

// Secure endpoints
[ApiController]
[Route("api/[controller]")]
[Authorize]  // Require authentication for all actions
public class ProductsController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]  // Public endpoint
    public ActionResult<IEnumerable<Product>> GetAll()
    {
        return Ok(GetProducts());
    }
    
    [HttpPost]
    [Authorize(Roles = "Admin")]  // Admin only
    public ActionResult<Product> Create(Product product)
    {
        return CreatedAtAction(nameof(GetById), new { id = 1 }, product);
    }
    
    [HttpDelete("{id}")]
    [Authorize(Policy = "CanEditProducts")]  // Policy-based
    public ActionResult Delete(int id)
    {
        return NoContent();
    }
}
```

### Input Validation & Sanitization

```csharp
using System.ComponentModel.DataAnnotations;

public class CreateProductDto
{
    [Required(ErrorMessage = "Name is required")]
    [StringLength(100, MinimumLength = 1)]
    [RegularExpression(@"^[a-zA-Z0-9\s-]+$", 
        ErrorMessage = "Name can only contain letters, numbers, spaces, and hyphens")]
    public string Name { get; set; } = "";
    
    [Range(0.01, 1000000, ErrorMessage = "Price must be between 0.01 and 1,000,000")]
    public decimal Price { get; set; }
    
    [StringLength(500)]
    public string? Description { get; set; }
    
    [Url(ErrorMessage = "Invalid URL format")]
    public string? Website { get; set; }
    
    [EmailAddress(ErrorMessage = "Invalid email format")]
    public string? ContactEmail { get; set; }
}

// Sanitize input
public class ProductService
{
    public async Task<Product> CreateAsync(CreateProductDto dto)
    {
        // Sanitize strings
        var product = new Product
        {
            Name = SanitizeInput(dto.Name),
            Description = SanitizeInput(dto.Description),
            Price = dto.Price
        };
        
        return await _repository.CreateAsync(product);
    }
    
    private string SanitizeInput(string? input)
    {
        if (string.IsNullOrWhiteSpace(input))
            return string.Empty;
        
        // Remove dangerous characters
        return input
            .Replace("<", "&lt;")
            .Replace(">", "&gt;")
            .Replace("\"", "&quot;")
            .Replace("'", "&#39;")
            .Trim();
    }
}
```

### CORS Configuration

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Add CORS
builder.Services.AddCors(options =>
{
    // Development - allow specific origin
    options.AddPolicy("Development", policy =>
    {
        policy.WithOrigins("http://localhost:3000", "http://localhost:4200")
              .AllowAnyMethod()
              .AllowAnyHeader()
              .AllowCredentials();
    });
    
    // Production - more restrictive
    options.AddPolicy("Production", policy =>
    {
        policy.WithOrigins("https://www.myapp.com")
              .WithMethods("GET", "POST", "PUT", "DELETE")
              .WithHeaders("Content-Type", "Authorization")
              .SetIsOriginAllowedToAllowWildcardSubdomains();
    });
});

var app = builder.Build();

// Use appropriate CORS policy
app.UseCors(app.Environment.IsDevelopment() ? "Development" : "Production");

app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

### Rate Limiting (.NET 8)

```csharp
using System.Threading.RateLimiting;

var builder = WebApplication.CreateBuilder(args);

// Add rate limiting
builder.Services.AddRateLimiter(options =>
{
    // Fixed window: 100 requests per minute
    options.AddFixedWindowLimiter("fixed", options =>
    {
        options.PermitLimit = 100;
        options.Window = TimeSpan.FromMinutes(1);
        options.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        options.QueueLimit = 10;
    });
    
    // Sliding window: 1000 requests per hour
    options.AddSlidingWindowLimiter("sliding", options =>
    {
        options.PermitLimit = 1000;
        options.Window = TimeSpan.FromHours(1);
        options.SegmentsPerWindow = 6;
    });
    
    // Token bucket: burst support
    options.AddTokenBucketLimiter("token", options =>
    {
        options.TokenLimit = 100;
        options.ReplenishmentPeriod = TimeSpan.FromMinutes(1);
        options.TokensPerPeriod = 50;
    });
});

var app = builder.Build();

app.UseRateLimiter();
app.MapControllers();
app.Run();

// Apply rate limiting to endpoints
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [EnableRateLimiting("fixed")]
    public ActionResult<IEnumerable<Product>> GetAll()
    {
        return Ok(GetProducts());
    }
    
    [HttpPost]
    [EnableRateLimiting("token")]
    public ActionResult<Product> Create(Product product)
    {
        return CreatedAtAction(nameof(GetById), new { id = 1 }, product);
    }
}
```

### Security Headers

```csharp
// Add security headers middleware
app.Use(async (context, next) =>
{
    context.Response.Headers.Add("X-Content-Type-Options", "nosniff");
    context.Response.Headers.Add("X-Frame-Options", "DENY");
    context.Response.Headers.Add("X-XSS-Protection", "1; mode=block");
    context.Response.Headers.Add("Referrer-Policy", "no-referrer");
    context.Response.Headers.Add("Content-Security-Policy", 
        "default-src 'self'; script-src 'self'; style-src 'self'");
    
    await next();
});

// Remove server header
app.Use(async (context, next) =>
{
    context.Response.Headers.Remove("Server");
    await next();
});
```

---

## Part 4: Performance Tips (10 minutes)

### Performance Checklist

```csharp
// ✅ 1. Use async/await for I/O operations
[HttpGet("{id}")]
public async Task<ActionResult<Product>> GetById(int id)
{
    var product = await _repository.GetByIdAsync(id);  // Non-blocking
    return Ok(product);
}

// ✅ 2. Implement caching
[HttpGet]
[ResponseCache(Duration = 60)]
public async Task<ActionResult<IEnumerable<Product>>> GetAll()
{
    var products = await _repository.GetAllAsync();
    return Ok(products);
}

// ✅ 3. Use pagination
[HttpGet]
public async Task<ActionResult<PagedResult<Product>>> GetAll(
    int page = 1, int pageSize = 10)
{
    var result = await _repository.GetPagedAsync(page, pageSize);
    return Ok(result);
}

// ✅ 4. Project only needed fields
var products = await _context.Products
    .Select(p => new ProductDto
    {
        Id = p.Id,
        Name = p.Name,
        Price = p.Price
    })
    .ToListAsync();

// ✅ 5. Use AsNoTracking for read-only queries
var products = await _context.Products
    .AsNoTracking()
    .ToListAsync();

// ✅ 6. Enable response compression
builder.Services.AddResponseCompression();
app.UseResponseCompression();

// ✅ 7. Use connection pooling (automatic in EF Core)
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(connectionString));

// ✅ 8. Implement proper logging levels
_logger.LogInformation("Getting product {ProductId}", id);  // Not LogDebug in production

// ✅ 9. Use compiled queries for frequent operations
private static readonly Func<DbContext, int, Task<Product?>> GetByIdQuery =
    EF.CompileAsyncQuery((DbContext ctx, int id) =>
        ctx.Set<Product>().FirstOrDefault(p => p.Id == id));

// ✅ 10. Minimize DTOs size
public class ProductListDto  // For list endpoints
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
}

public class ProductDetailDto  // For detail endpoint
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string Description { get; set; } = "";
    public decimal Price { get; set; }
    public List<ReviewDto> Reviews { get; set; } = new();
    // ... more details
}
```

### Monitoring & Diagnostics

```csharp
// Health checks
builder.Services.AddHealthChecks()
    .AddDbContextCheck<ApplicationDbContext>()
    .AddRedis(builder.Configuration["Redis:ConnectionString"]!);

app.MapHealthChecks("/health");
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready")
});

// Application Insights (Azure)
builder.Services.AddApplicationInsightsTelemetry();

// Custom metrics
[HttpGet]
public async Task<ActionResult<IEnumerable<Product>>> GetAll()
{
    var stopwatch = Stopwatch.StartNew();
    
    var products = await _repository.GetAllAsync();
    
    stopwatch.Stop();
    _logger.LogInformation("GetAll completed in {Duration}ms", 
        stopwatch.ElapsedMilliseconds);
    
    return Ok(products);
}
```

---

## Part 5: Week Review & Key Concepts (11 minutes)

### Web API Fundamentals (Days 16-19)

```csharp
// Day 16: Basics
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public ActionResult<IEnumerable<Product>> GetAll() => Ok(products);
    
    [HttpPost]
    public ActionResult<Product> Create(Product product) =>
        CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
}

// Day 17: Model Binding & Validation
public class Product
{
    [Required]
    [StringLength(100)]
    public string Name { get; set; } = "";
    
    [Range(0.01, double.MaxValue)]
    public decimal Price { get; set; }
}

// Day 18: Entity Framework Core
public class ApplicationDbContext : DbContext
{
    public DbSet<Product> Products { get; set; }
    public DbSet<Category> Categories { get; set; }
}

// Day 19: Repository Pattern
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id);
    Task<IEnumerable<Product>> GetAllAsync();
    Task<Product> CreateAsync(Product product);
}
```

### Advanced Topics (Days 20-24)

```csharp
// Day 20: Middleware & Filters
app.UseMiddleware<RequestTimingMiddleware>();

[ServiceFilter(typeof(LogActionFilter))]
public class ProductsController : ControllerBase { }

// Day 21: Dependency Injection
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddSingleton<ICacheService, CacheService>();
builder.Services.AddTransient<IEmailService, EmailService>();

// Day 22: Testing
[Fact]
public async Task GetById_ExistingProduct_ReturnsOk()
{
    // Arrange
    _mockService.Setup(s => s.GetByIdAsync(1))
        .ReturnsAsync(new Product { Id = 1 });
    
    // Act
    var result = await _controller.GetById(1);
    
    // Assert
    result.Result.Should().BeOfType<OkObjectResult>();
}

// Day 23: Versioning & Documentation
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
public class ProductsController : ControllerBase { }

// Day 24: Performance & Caching
[ResponseCache(Duration = 60)]
public async Task<ActionResult> Get()
{
    var cached = await _cache.GetAsync<Product>("key");
    return Ok(cached);
}
```

### Complete API Example

```csharp
// Program.cs - Complete setup
var builder = WebApplication.CreateBuilder(args);

// Services
builder.Services.AddControllers();
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

// Dependency Injection
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();

// Caching
builder.Services.AddResponseCaching();
builder.Services.AddStackExchangeRedisCache(options =>
    options.Configuration = builder.Configuration["Redis:ConnectionString"]);

// Versioning
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
});

// Documentation
builder.Services.AddSwaggerGen();

// Authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(/* options */);

// CORS
builder.Services.AddCors(options =>
    options.AddPolicy("Default", policy =>
        policy.AllowAnyOrigin().AllowAnyMethod().AllowAnyHeader()));

var app = builder.Build();

// Middleware pipeline
app.UseExceptionHandler();
app.UseResponseCompression();
app.UseResponseCaching();
app.UseHttpsRedirection();
app.UseCors("Default");
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

---

## Key Takeaways

1. **RESTful design**: Resource-based URLs, proper HTTP methods and status codes
2. **Error handling**: Global exception handling with ProblemDetails
3. **Security**: Authentication, authorization, CORS, rate limiting, input validation
4. **Performance**: Caching, compression, async/await, pagination, query optimization
5. **Testing**: Unit tests with mocks, integration tests with WebApplicationFactory
6. **Versioning**: Support multiple API versions smoothly
7. **Documentation**: Swagger/OpenAPI with XML comments
8. **Best practices**: DI, repository pattern, separation of concerns

---

## Real-World Checklist

Before deploying your API:

```
□ Authentication & authorization implemented
□ Input validation on all endpoints
□ Global exception handling configured
□ CORS properly configured
□ Rate limiting enabled
□ HTTPS enforced
□ Sensitive data not logged
□ Connection strings in configuration (not code)
□ Health checks implemented
□ Caching strategy in place
□ Response compression enabled
□ API versioning strategy defined
□ Comprehensive error responses
□ Logging configured (not console in production)
□ Tests cover critical paths
□ API documentation up to date
□ Performance tested under load
□ Database queries optimized
□ Pagination on list endpoints
□ Security headers configured
□ Monitoring/telemetry enabled
```

---

## Next Steps

1. **Build a complete API** with all concepts covered
2. **Deploy to Azure** or other cloud platform
3. **Learn more**:
   - GraphQL as alternative to REST
   - gRPC for high-performance APIs
   - Microservices architecture
   - Docker containerization
   - CI/CD pipelines
   - API Gateway patterns

---

## Comparison Summary

### Python FastAPI
- Automatic OpenAPI docs
- Type hints for validation
- Async/await support
- Fast and modern

### Java Spring Boot
- Mature ecosystem
- Strong enterprise support
- Extensive middleware
- Excellent documentation

### ASP.NET Core
- High performance
- Cross-platform
- Built-in DI
- Strong typing with C#
- Excellent tooling

---

## Congratulations! 🎉

You've completed the Web APIs training week. You now have the knowledge to:
- Build production-ready RESTful APIs
- Implement security and authentication
- Optimize for performance
- Test thoroughly
- Follow industry best practices

Keep building, learning, and improving! 🚀
