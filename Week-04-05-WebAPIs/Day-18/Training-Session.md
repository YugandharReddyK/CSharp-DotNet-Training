# Day 18: Validation & Error Handling

## Training Session (1 hour)

### Session Objectives
- Master data validation techniques
- Implement FluentValidation
- Handle errors gracefully
- Create consistent error responses
- Use problem details for standard errors

---

## Part 1: Data Annotations Validation (12 minutes)

### Built-in Validation Attributes

```csharp
public class CreateProductRequest
{
    [Required(ErrorMessage = "Name is required")]
    [StringLength(100, MinimumLength = 3, 
        ErrorMessage = "Name must be between 3 and 100 characters")]
    public string Name { get; set; } = string.Empty;
    
    [Required]
    [Range(0.01, 10000, ErrorMessage = "Price must be between 0.01 and 10000")]
    public decimal Price { get; set; }
    
    [Required]
    [RegularExpression(@"^[A-Z]{2}\d{4}$", 
        ErrorMessage = "SKU must be in format XX9999")]
    public string Sku { get; set; } = string.Empty;
    
    [EmailAddress(ErrorMessage = "Invalid email format")]
    public string? ContactEmail { get; set; }
    
    [Url(ErrorMessage = "Invalid URL format")]
    public string? Website { get; set; }
    
    [Phone(ErrorMessage = "Invalid phone format")]
    public string? Phone { get; set; }
    
    [StringLength(500, ErrorMessage = "Description too long")]
    public string? Description { get; set; }
    
    [Range(0, int.MaxValue, ErrorMessage = "Stock cannot be negative")]
    public int Stock { get; set; }
    
    [Required]
    public string Category { get; set; } = string.Empty;
}

[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    [HttpPost]
    public IActionResult Create([FromBody] CreateProductRequest request)
    {
        if (!ModelState.IsValid)
        {
            return BadRequest(ModelState);
        }
        
        // Process valid request
        return CreatedAtAction(nameof(GetById), new { id = 1 }, request);
    }
    
    [HttpGet("{id}")]
    public IActionResult GetById(int id) => Ok(new { id });
}
```

### Custom Validation Attributes

```csharp
public class FutureDateAttribute : ValidationAttribute
{
    protected override ValidationResult? IsValid(
        object? value, 
        ValidationContext validationContext)
    {
        if (value is DateTime date)
        {
            if (date <= DateTime.Now)
            {
                return new ValidationResult(
                    "Date must be in the future");
            }
        }
        
        return ValidationResult.Success;
    }
}

public class AllowedValuesAttribute : ValidationAttribute
{
    private readonly string[] allowedValues;
    
    public AllowedValuesAttribute(params string[] allowedValues)
    {
        this.allowedValues = allowedValues;
    }
    
    protected override ValidationResult? IsValid(
        object? value,
        ValidationContext validationContext)
    {
        if (value is string str && !allowedValues.Contains(str))
        {
            return new ValidationResult(
                $"Value must be one of: {string.Join(", ", allowedValues)}");
        }
        
        return ValidationResult.Success;
    }
}

// Usage
public class CreateOrderRequest
{
    [FutureDate]
    public DateTime DeliveryDate { get; set; }
    
    [AllowedValues("pending", "confirmed", "shipped", "delivered")]
    public string Status { get; set; } = "pending";
}
```

---

## Part 2: FluentValidation (15 minutes)

### Installation and Setup

```bash
dotnet add package FluentValidation.AspNetCore
```

```csharp
// Program.cs
builder.Services.AddFluentValidationAutoValidation();
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

### Creating Validators

```csharp
public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductRequestValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .Length(3, 100).WithMessage("Name must be 3-100 characters");
        
        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("Price must be positive")
            .LessThanOrEqualTo(10000).WithMessage("Price too high");
        
        RuleFor(x => x.Sku)
            .NotEmpty()
            .Matches(@"^[A-Z]{2}\d{4}$")
            .WithMessage("SKU must be format XX9999");
        
        RuleFor(x => x.ContactEmail)
            .EmailAddress().When(x => !string.IsNullOrEmpty(x.ContactEmail))
            .WithMessage("Invalid email");
        
        RuleFor(x => x.Category)
            .NotEmpty()
            .Must(BeValidCategory)
            .WithMessage("Invalid category");
        
        RuleFor(x => x.Stock)
            .GreaterThanOrEqualTo(0);
    }
    
    private bool BeValidCategory(string category)
    {
        var validCategories = new[] { "Electronics", "Clothing", "Food", "Books" };
        return validCategories.Contains(category);
    }
}
```

### Complex Validation Rules

```csharp
public class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderRequestValidator()
    {
        RuleFor(x => x.CustomerId)
            .NotEmpty();
        
        RuleFor(x => x.Items)
            .NotEmpty().WithMessage("Order must have at least one item")
            .Must(items => items.Count <= 50)
            .WithMessage("Order cannot have more than 50 items");
        
        RuleForEach(x => x.Items)
            .SetValidator(new OrderItemValidator());
        
        RuleFor(x => x.ShippingAddress)
            .NotNull()
            .SetValidator(new ShippingAddressValidator());
        
        RuleFor(x => x.DeliveryDate)
            .GreaterThan(DateTime.Now.AddDays(2))
            .WithMessage("Delivery must be at least 2 days from now");
        
        // Custom rule with multiple properties
        RuleFor(x => x)
            .Must(HaveValidTotal)
            .WithMessage("Order total is invalid")
            .When(x => x.Items.Any());
    }
    
    private bool HaveValidTotal(CreateOrderRequest order)
    {
        var calculatedTotal = order.Items.Sum(i => i.Quantity * i.Price);
        return Math.Abs(calculatedTotal - order.Total) < 0.01m;
    }
}

public class OrderItemValidator : AbstractValidator<OrderItemRequest>
{
    public OrderItemValidator()
    {
        RuleFor(x => x.ProductId).GreaterThan(0);
        RuleFor(x => x.Quantity).InclusiveBetween(1, 100);
        RuleFor(x => x.Price).GreaterThan(0);
    }
}

public class ShippingAddressValidator : AbstractValidator<ShippingAddress>
{
    public ShippingAddressValidator()
    {
        RuleFor(x => x.Street).NotEmpty().MaximumLength(200);
        RuleFor(x => x.City).NotEmpty().MaximumLength(100);
        RuleFor(x => x.State).NotEmpty().Length(2);
        RuleFor(x => x.ZipCode).Matches(@"^\d{5}(-\d{4})?$");
        RuleFor(x => x.Country).NotEmpty().Length(2);
    }
}
```

### Async Validation

```csharp
public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    private readonly IUserRepository userRepository;
    
    public CreateUserRequestValidator(IUserRepository userRepository)
    {
        this.userRepository = userRepository;
        
        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress()
            .MustAsync(BeUniqueEmail)
            .WithMessage("Email already exists");
        
        RuleFor(x => x.Username)
            .NotEmpty()
            .Length(3, 20)
            .MustAsync(BeUniqueUsername)
            .WithMessage("Username already taken");
    }
    
    private async Task<bool> BeUniqueEmail(string email, CancellationToken ct)
    {
        return !await userRepository.EmailExistsAsync(email, ct);
    }
    
    private async Task<bool> BeUniqueUsername(string username, CancellationToken ct)
    {
        return !await userRepository.UsernameExistsAsync(username, ct);
    }
}
```

---

## Part 3: Error Handling Middleware (13 minutes)

### Global Exception Handler

```csharp
public class GlobalExceptionHandler : IExceptionHandler
{
    private readonly ILogger<GlobalExceptionHandler> logger;
    
    public GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    {
        this.logger = logger;
    }
    
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        logger.LogError(exception, "An error occurred");
        
        var problemDetails = exception switch
        {
            NotFoundException notFound => new ProblemDetails
            {
                Status = StatusCodes.Status404NotFound,
                Title = "Resource not found",
                Detail = notFound.Message,
                Instance = httpContext.Request.Path
            },
            ValidationException validation => new ValidationProblemDetails
            {
                Status = StatusCodes.Status400BadRequest,
                Title = "Validation error",
                Detail = validation.Message,
                Instance = httpContext.Request.Path
            },
            UnauthorizedAccessException => new ProblemDetails
            {
                Status = StatusCodes.Status401Unauthorized,
                Title = "Unauthorized",
                Detail = "You are not authorized to access this resource",
                Instance = httpContext.Request.Path
            },
            _ => new ProblemDetails
            {
                Status = StatusCodes.Status500InternalServerError,
                Title = "An error occurred",
                Detail = "An unexpected error occurred",
                Instance = httpContext.Request.Path
            }
        };
        
        problemDetails.Extensions["traceId"] = httpContext.TraceIdentifier;
        problemDetails.Extensions["timestamp"] = DateTime.UtcNow;
        
        httpContext.Response.StatusCode = problemDetails.Status ?? 500;
        await httpContext.Response.WriteAsJsonAsync(problemDetails, cancellationToken);
        
        return true;
    }
}

// Register in Program.cs
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();

app.UseExceptionHandler();
```

### Custom Exceptions

```csharp
public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message) { }
    
    public NotFoundException(string name, object key)
        : base($"{name} with key {key} was not found") { }
}

public class ValidationException : Exception
{
    public IDictionary<string, string[]> Errors { get; }
    
    public ValidationException(IDictionary<string, string[]> errors)
        : base("Validation failed")
    {
        Errors = errors;
    }
}

public class BusinessRuleException : Exception
{
    public BusinessRuleException(string message) : base(message) { }
}

// Usage in controller
[HttpGet("{id}")]
public IActionResult GetProduct(int id)
{
    var product = productRepository.GetById(id);
    
    if (product == null)
    {
        throw new NotFoundException("Product", id);
    }
    
    return Ok(product);
}
```

---

## Part 4: Problem Details (10 minutes)

### RFC 7807 Problem Details

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        var product = GetProduct(id);
        
        if (product == null)
        {
            return Problem(
                statusCode: 404,
                title: "Product not found",
                detail: $"Product with ID {id} does not exist",
                instance: HttpContext.Request.Path
            );
        }
        
        return Ok(product);
    }
    
    [HttpPost]
    public IActionResult Create([FromBody] CreateProductRequest request)
    {
        if (!ModelState.IsValid)
        {
            return ValidationProblem(ModelState);
        }
        
        if (ProductExists(request.Sku))
        {
            return Problem(
                statusCode: 409,
                title: "Product already exists",
                detail: $"Product with SKU {request.Sku} already exists",
                type: "https://api.example.com/errors/duplicate-product"
            );
        }
        
        return CreatedAtAction(nameof(GetById), new { id = 1 }, request);
    }
}
```

### Custom Problem Details

```csharp
public class CustomProblemDetails : ProblemDetails
{
    public string ErrorCode { get; set; } = string.Empty;
    public IDictionary<string, object>? AdditionalData { get; set; }
}

public static class ProblemDetailsExtensions
{
    public static IActionResult ToProblemDetails(
        this Exception exception,
        HttpContext context)
    {
        var problemDetails = new CustomProblemDetails
        {
            Status = GetStatusCode(exception),
            Title = GetTitle(exception),
            Detail = exception.Message,
            Instance = context.Request.Path,
            ErrorCode = GetErrorCode(exception),
            AdditionalData = GetAdditionalData(exception)
        };
        
        problemDetails.Extensions["traceId"] = context.TraceIdentifier;
        problemDetails.Extensions["timestamp"] = DateTime.UtcNow;
        
        return new ObjectResult(problemDetails)
        {
            StatusCode = problemDetails.Status
        };
    }
    
    private static int GetStatusCode(Exception exception) => exception switch
    {
        NotFoundException => 404,
        ValidationException => 400,
        UnauthorizedAccessException => 401,
        BusinessRuleException => 422,
        _ => 500
    };
    
    private static string GetTitle(Exception exception) => exception switch
    {
        NotFoundException => "Resource not found",
        ValidationException => "Validation failed",
        UnauthorizedAccessException => "Unauthorized",
        BusinessRuleException => "Business rule violation",
        _ => "An error occurred"
    };
    
    private static string GetErrorCode(Exception exception) => exception switch
    {
        NotFoundException => "NOT_FOUND",
        ValidationException => "VALIDATION_ERROR",
        BusinessRuleException => "BUSINESS_RULE_ERROR",
        _ => "INTERNAL_ERROR"
    };
    
    private static IDictionary<string, object>? GetAdditionalData(Exception exception)
    {
        if (exception is ValidationException validation)
        {
            return new Dictionary<string, object>
            {
                ["errors"] = validation.Errors
            };
        }
        
        return null;
    }
}
```

---

## Part 5: Best Practices (10 minutes)

### Validation Strategies

```csharp
// ✅ GOOD - Validate early
[HttpPost]
public IActionResult Create([FromBody] CreateProductRequest request)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }
    
    // Business logic here
}

// ✅ GOOD - Separate validation concerns
public class ProductService
{
    public async Task<Result<Product>> CreateProductAsync(CreateProductRequest request)
    {
        // Validate business rules
        if (await productRepository.ExistsBySkuAsync(request.Sku))
        {
            return Result<Product>.Failure("Product with this SKU already exists");
        }
        
        // Create product
        var product = new Product
        {
            Name = request.Name,
            Price = request.Price,
            Sku = request.Sku
        };
        
        await productRepository.AddAsync(product);
        return Result<Product>.Success(product);
    }
}

public class Result<T>
{
    public bool IsSuccess { get; set; }
    public T? Value { get; set; }
    public string? Error { get; set; }
    
    public static Result<T> Success(T value) => 
        new() { IsSuccess = true, Value = value };
    
    public static Result<T> Failure(string error) => 
        new() { IsSuccess = false, Error = error };
}
```

### Error Response Consistency

```csharp
// Consistent error response model
public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string Message { get; set; } = string.Empty;
    public Dictionary<string, string[]>? Errors { get; set; }
    public string TraceId { get; set; } = string.Empty;
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
}

// Extension method for consistent responses
public static class ControllerExtensions
{
    public static IActionResult ErrorResponse(
        this ControllerBase controller,
        int statusCode,
        string message,
        Dictionary<string, string[]>? errors = null)
    {
        var response = new ErrorResponse
        {
            StatusCode = statusCode,
            Message = message,
            Errors = errors,
            TraceId = controller.HttpContext.TraceIdentifier
        };
        
        return new ObjectResult(response) { StatusCode = statusCode };
    }
}

// Usage
[HttpPost]
public IActionResult Create([FromBody] CreateProductRequest request)
{
    if (!ModelState.IsValid)
    {
        var errors = ModelState
            .Where(x => x.Value?.Errors.Count > 0)
            .ToDictionary(
                x => x.Key,
                x => x.Value!.Errors.Select(e => e.ErrorMessage).ToArray()
            );
        
        return this.ErrorResponse(400, "Validation failed", errors);
    }
    
    // Process request
}
```

---

## Key Takeaways

1. **Data Annotations**: Quick validation for simple scenarios
2. **FluentValidation**: Complex validation logic with better organization
3. **Global Handler**: Centralized exception handling
4. **Problem Details**: Standard error format (RFC 7807)
5. **Consistency**: Keep error responses predictable

---

## Next Session Preview
Tomorrow: Authentication and Authorization in Web APIs
