# Day 18: Practice Exercises

## Exercise 1: FluentValidation Implementation (90 minutes)

Build a complete product management API with comprehensive validation.

### Requirements

Implement validators for all request models with complex validation rules.

### Models and Validators

```csharp
public class CreateProductRequest
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Sku { get; set; } = string.Empty;
    public string Category { get; set; } = string.Empty;
    public string? Description { get; set; }
    public int Stock { get; set; }
    public List<string> Tags { get; set; } = new();
    public ProductSpecifications? Specifications { get; set; }
}

public class ProductSpecifications
{
    public decimal? Weight { get; set; }
    public Dimensions? Dimensions { get; set; }
    public string? Color { get; set; }
}

public class Dimensions
{
    public decimal Length { get; set; }
    public decimal Width { get; set; }
    public decimal Height { get; set; }
}

// TODO: Implement validators with these rules:
// 1. Name: Required, 3-100 characters, no special characters except spaces and hyphens
// 2. Price: Required, between 0.01 and 999999.99, max 2 decimal places
// 3. SKU: Required, format XX9999 (2 uppercase letters + 4 digits), must be unique
// 4. Category: Required, must be one of: Electronics, Clothing, Food, Books, Sports, Home
// 5. Description: Optional, max 1000 characters
// 6. Stock: Required, 0-10000
// 7. Tags: Max 10 tags, each tag 2-30 characters
// 8. Weight: If provided, must be 0.01-1000 kg
// 9. Dimensions: If provided, all values must be > 0 and < 1000 cm
// 10. Color: If provided, must be valid hex color (#RRGGBB) or color name

public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductRequestValidator()
    {
        // TODO: Implement all validation rules
    }
}
```

### Update Request Validation

```csharp
public class UpdateProductRequest
{
    public string? Name { get; set; }
    public decimal? Price { get; set; }
    public string? Description { get; set; }
    public int? Stock { get; set; }
    public List<string>? Tags { get; set; }
}

// TODO: Implement validator
// Rules: Only validate provided fields (partial update)
// Same rules as create, but all optional

public class UpdateProductRequestValidator : AbstractValidator<UpdateProductRequest>
{
    public UpdateProductRequestValidator()
    {
        // TODO: Implement with When() conditions
    }
}
```

### Async Validation

```csharp
public interface IProductRepository
{
    Task<bool> SkuExistsAsync(string sku, CancellationToken ct = default);
    Task<bool> SkuExistsForOtherProductAsync(int id, string sku, CancellationToken ct = default);
}

// TODO: Add async validation for SKU uniqueness
// - On create: SKU must not exist
// - On update: SKU must not exist for other products
```

---

## Exercise 2: Global Error Handling (75 minutes)

Implement a comprehensive error handling system.

### Requirements

1. Custom exception types
2. Global exception handler
3. Consistent error responses
4. Logging integration

### Custom Exceptions

```csharp
// TODO: Implement these exception classes

public class NotFoundException : Exception
{
    // Constructor with entity name and key
    // Constructor with custom message
}

public class ValidationException : Exception
{
    public IDictionary<string, string[]> Errors { get; }
    // Constructor accepting validation errors
}

public class DuplicateException : Exception
{
    // Constructor with entity name and key
}

public class BusinessRuleException : Exception
{
    public string RuleCode { get; }
    // Constructor with rule code and message
}

public class InsufficientStockException : BusinessRuleException
{
    public int RequestedQuantity { get; }
    public int AvailableQuantity { get; }
    // Constructor with quantities
}
```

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
        // TODO: Implement exception handling for all custom exceptions
        // - Log appropriately (Error for 500s, Warning for 400s, Info for 404s)
        // - Return appropriate status codes
        // - Include error details
        // - Add traceId for tracking
        // - Don't expose sensitive information in production
        
        throw new NotImplementedException();
    }
}
```

### Error Response Models

```csharp
public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Message { get; set; } = string.Empty;
    public string? Detail { get; set; }
    public Dictionary<string, string[]>? Errors { get; set; }
    public string TraceId { get; set; } = string.Empty;
    public DateTime Timestamp { get; set; }
    public string? HelpLink { get; set; }
}

// TODO: Create extension methods to build error responses
public static class ErrorResponseExtensions
{
    public static ErrorResponse ToErrorResponse(
        this Exception exception,
        HttpContext context)
    {
        // TODO: Map exceptions to error responses
        throw new NotImplementedException();
    }
}
```

---

## Exercise 3: API with Complete Error Handling (120 minutes)

Build a complete order processing API with validation and error handling.

### Requirements

Implement order API with:
1. Create order with validation
2. Update order status with business rules
3. Cancel order with validations
4. Process payment with error handling

### Models

```csharp
public class CreateOrderRequest
{
    public string CustomerId { get; set; } = string.Empty;
    public List<OrderItemRequest> Items { get; set; } = new();
    public ShippingAddress ShippingAddress { get; set; } = new();
    public string PaymentMethod { get; set; } = string.Empty;
    public string? CouponCode { get; set; }
}

public class OrderItemRequest
{
    public int ProductId { get; set; }
    public int Quantity { get; set; }
}

public class ShippingAddress
{
    public string FullName { get; set; } = string.Empty;
    public string Street { get; set; } = string.Empty;
    public string City { get; set; } = string.Empty;
    public string State { get; set; } = string.Empty;
    public string ZipCode { get; set; } = string.Empty;
    public string Country { get; set; } = string.Empty;
    public string? Phone { get; set; }
}

public class UpdateOrderStatusRequest
{
    public string Status { get; set; } = string.Empty;
    public string? Notes { get; set; }
}
```

### Validators

```csharp
// TODO: Implement comprehensive validators

public class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    // Rules:
    // - CustomerId: Required, valid GUID or customer ID format
    // - Items: At least 1, max 50 items
    // - Each item: Valid ProductId, Quantity 1-100
    // - ShippingAddress: All required fields validated
    // - PaymentMethod: One of: CreditCard, PayPal, BankTransfer
    // - CouponCode: If provided, valid format (6-20 alphanumeric)
}

public class OrderItemRequestValidator : AbstractValidator<OrderItemRequest>
{
    private readonly IProductRepository productRepository;
    
    public OrderItemRequestValidator(IProductRepository productRepository)
    {
        this.productRepository = productRepository;
    }
    
    // TODO: Implement with async validation
    // - ProductId must exist
    // - Sufficient stock available
}

public class ShippingAddressValidator : AbstractValidator<ShippingAddress>
{
    // TODO: Implement address validation
    // - All fields validated for proper format
    // - ZipCode matches country format
    // - Phone number if provided
}
```

### Controller with Error Handling

```csharp
[ApiController]
[Route("api/orders")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService orderService;
    private readonly ILogger<OrdersController> logger;
    
    public OrdersController(
        IOrderService orderService,
        ILogger<OrdersController> logger)
    {
        this.orderService = orderService;
        this.logger = logger;
    }
    
    [HttpPost]
    public async Task<IActionResult> Create(
        [FromBody] CreateOrderRequest request,
        CancellationToken ct)
    {
        // TODO: 
        // 1. Validation is automatic via FluentValidation
        // 2. Call service layer
        // 3. Handle service exceptions (they'll be caught by global handler)
        // 4. Return appropriate response
        
        throw new NotImplementedException();
    }
    
    [HttpGet("{id:int}")]
    public async Task<IActionResult> GetById(int id, CancellationToken ct)
    {
        // TODO:
        // - Get order by ID
        // - Throw NotFoundException if not found
        // - Return order
        
        throw new NotImplementedException();
    }
    
    [HttpPut("{id:int}/status")]
    public async Task<IActionResult> UpdateStatus(
        int id,
        [FromBody] UpdateOrderStatusRequest request,
        CancellationToken ct)
    {
        // TODO:
        // - Validate status transition
        // - Update order
        // - Handle business rule violations
        
        throw new NotImplementedException();
    }
    
    [HttpPost("{id:int}/cancel")]
    public async Task<IActionResult> Cancel(int id, CancellationToken ct)
    {
        // TODO:
        // - Check if order can be cancelled
        // - Cancel order
        // - Handle errors
        
        throw new NotImplementedException();
    }
    
    [HttpPost("{id:int}/process-payment")]
    public async Task<IActionResult> ProcessPayment(int id, CancellationToken ct)
    {
        // TODO:
        // - Process payment
        // - Handle payment failures
        // - Update order status
        
        throw new NotImplementedException();
    }
}
```

### Service Layer with Business Rules

```csharp
public interface IOrderService
{
    Task<Order> CreateOrderAsync(CreateOrderRequest request, CancellationToken ct);
    Task<Order> GetByIdAsync(int id, CancellationToken ct);
    Task UpdateStatusAsync(int id, string status, string? notes, CancellationToken ct);
    Task CancelOrderAsync(int id, CancellationToken ct);
    Task ProcessPaymentAsync(int id, CancellationToken ct);
}

public class OrderService : IOrderService
{
    // TODO: Implement service methods with business logic
    // Throw appropriate exceptions:
    // - NotFoundException when order not found
    // - BusinessRuleException when business rules violated
    // - InsufficientStockException when stock unavailable
    // - etc.
    
    public async Task<Order> CreateOrderAsync(
        CreateOrderRequest request,
        CancellationToken ct)
    {
        // Business rules:
        // 1. Validate customer exists
        // 2. Check all products exist and have sufficient stock
        // 3. Validate coupon if provided
        // 4. Calculate totals
        // 5. Reserve stock
        // 6. Create order
        
        throw new NotImplementedException();
    }
    
    public async Task UpdateStatusAsync(
        int id,
        string status,
        string? notes,
        CancellationToken ct)
    {
        // Business rules for status transitions:
        // Pending -> Confirmed -> Shipped -> Delivered
        // Any state -> Cancelled (except Delivered)
        // Throw BusinessRuleException for invalid transitions
        
        throw new NotImplementedException();
    }
    
    public async Task CancelOrderAsync(int id, CancellationToken ct)
    {
        // Business rules:
        // - Can only cancel if status is Pending or Confirmed
        // - Release reserved stock
        // - Refund payment if already processed
        
        throw new NotImplementedException();
    }
}
```

---

## Exercise 4: Problem Details Implementation (60 minutes)

Implement RFC 7807 Problem Details for all errors.

### Requirements

Create problem details responses for different error scenarios.

### Implementation

```csharp
public class ProblemDetailsFactory
{
    public static ProblemDetails CreateNotFound(
        string resourceType,
        object id,
        string instance)
    {
        // TODO: Create 404 problem details
        throw new NotImplementedException();
    }
    
    public static ValidationProblemDetails CreateValidation(
        IDictionary<string, string[]> errors,
        string instance)
    {
        // TODO: Create 400 validation problem details
        throw new NotImplementedException();
    }
    
    public static ProblemDetails CreateConflict(
        string message,
        string instance)
    {
        // TODO: Create 409 conflict problem details
        throw new NotImplementedException();
    }
    
    public static ProblemDetails CreateBusinessRule(
        string ruleCode,
        string message,
        string instance)
    {
        // TODO: Create 422 unprocessable entity problem details
        throw new NotImplementedException();
    }
    
    public static ProblemDetails CreateInternalError(
        string instance,
        bool includeDetails = false,
        Exception? exception = null)
    {
        // TODO: Create 500 internal error problem details
        // Only include exception details in development
        throw new NotImplementedException();
    }
}

// Custom problem details types
public class BusinessRuleProblemDetails : ProblemDetails
{
    public string RuleCode { get; set; } = string.Empty;
    public Dictionary<string, object>? RuleData { get; set; }
}

// Extension methods
public static class ProblemDetailsExtensions
{
    public static ProblemDetails WithTraceId(
        this ProblemDetails problemDetails,
        string traceId)
    {
        problemDetails.Extensions["traceId"] = traceId;
        return problemDetails;
    }
    
    public static ProblemDetails WithTimestamp(
        this ProblemDetails problemDetails)
    {
        problemDetails.Extensions["timestamp"] = DateTime.UtcNow;
        return problemDetails;
    }
    
    public static ProblemDetails WithHelpLink(
        this ProblemDetails problemDetails,
        string helpLink)
    {
        problemDetails.Extensions["helpLink"] = helpLink;
        return problemDetails;
    }
}
```

---

## Exercise 5: Testing Validation and Error Handling (90 minutes)

Write comprehensive tests for validation and error scenarios.

### Test Cases

```csharp
public class ProductValidationTests
{
    private readonly CreateProductRequestValidator validator;
    
    public ProductValidationTests()
    {
        validator = new CreateProductRequestValidator();
    }
    
    [Fact]
    public void Validate_ValidProduct_ShouldPass()
    {
        // TODO: Test valid product
    }
    
    [Theory]
    [InlineData("", false)]  // Empty name
    [InlineData("AB", false)]  // Too short
    [InlineData("Valid Product", true)]
    public void Validate_Name_ReturnsExpectedResult(string name, bool isValid)
    {
        // TODO: Test name validation
    }
    
    [Theory]
    [InlineData(0, false)]  // Zero
    [InlineData(-10, false)]  // Negative
    [InlineData(0.01, true)]  // Min valid
    [InlineData(100.50, true)]  // Valid
    [InlineData(1000000, false)]  // Too high
    public void Validate_Price_ReturnsExpectedResult(decimal price, bool isValid)
    {
        // TODO: Test price validation
    }
    
    [Theory]
    [InlineData("AB1234", true)]  // Valid format
    [InlineData("AB123", false)]  // Too short
    [InlineData("123456", false)]  // No letters
    [InlineData("ABCD12", false)]  // Wrong format
    public void Validate_Sku_ReturnsExpectedResult(string sku, bool isValid)
    {
        // TODO: Test SKU validation
    }
}

public class OrdersControllerTests
{
    private readonly HttpClient client;
    
    public OrdersControllerTests()
    {
        var factory = new WebApplicationFactory<Program>();
        client = factory.CreateClient();
    }
    
    [Fact]
    public async Task CreateOrder_WithValidData_ReturnsCreated()
    {
        // TODO: Test successful order creation
    }
    
    [Fact]
    public async Task CreateOrder_WithInvalidData_ReturnsBadRequest()
    {
        // TODO: Test validation errors
    }
    
    [Fact]
    public async Task GetOrder_WithInvalidId_ReturnsNotFound()
    {
        // TODO: Test 404 response
    }
    
    [Fact]
    public async Task UpdateStatus_WithInvalidTransition_ReturnsUnprocessableEntity()
    {
        // TODO: Test business rule violation
    }
    
    [Fact]
    public async Task CancelOrder_WhenAlreadyShipped_ReturnsConflict()
    {
        // TODO: Test conflict scenario
    }
}
```

---

## Bonus Challenge: Advanced Validation

Implement these advanced validation scenarios:

1. **Cross-field validation**: Delivery date must be after order date
2. **Conditional validation**: If express shipping, delivery date within 2 days
3. **Collection validation**: All order items must be from same seller
4. **External validation**: Validate address with external API
5. **Custom error codes**: Map validation errors to custom error codes

---

## Submission Checklist

- [ ] All validators implemented with FluentValidation
- [ ] Custom exceptions defined
- [ ] Global exception handler working
- [ ] Consistent error responses
- [ ] Problem Details implemented
- [ ] Comprehensive tests written
- [ ] Business rules enforced
- [ ] Proper logging in place

Good luck! 🚀
