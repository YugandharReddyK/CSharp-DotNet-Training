# Day 25: Comprehensive Project - E-Commerce API

## Project Overview

Build a complete, production-ready e-commerce API applying all concepts learned throughout the training.

**Estimated Time**: 480 minutes (8 hours)

---

## Project Requirements

### Functional Requirements

1. **Product Management**
   - CRUD operations for products
   - Product categories and tags
   - Product search and filtering
   - Inventory management

2. **Order Management**
   - Create and manage orders
   - Order status tracking
   - Order history

3. **User Management**
   - User registration and authentication
   - User profiles
   - Role-based access control

4. **Shopping Cart**
   - Add/remove items
   - Update quantities
   - Calculate totals

5. **Payment Processing**
   - Process payments (simulated)
   - Payment history
   - Refunds

### Technical Requirements

1. **Authentication & Authorization**
   - JWT-based authentication
   - Role-based authorization (Admin, Manager, Customer)
   - API key support for service accounts

2. **API Design**
   - RESTful endpoints
   - Proper HTTP methods and status codes
   - Versioning (v1 and v2)
   - HATEOAS links

3. **Data Validation**
   - FluentValidation for all inputs
   - Custom validation rules
   - Comprehensive error responses

4. **Performance**
   - Response caching
   - Distributed caching with Redis
   - Query optimization
   - Response compression

5. **Documentation**
   - Swagger/OpenAPI documentation
   - XML comments
   - Request/response examples
   - Authentication documentation

6. **Testing**
   - Unit tests (80%+ coverage)
   - Integration tests
   - Load tests

7. **Middleware & Filters**
   - Request logging
   - Exception handling
   - Rate limiting
   - Performance monitoring

8. **Best Practices**
   - Dependency injection
   - Repository pattern
   - Service layer
   - DTOs for request/response
   - Async/await throughout

---

## Project Structure

```
ECommerceAPI/
├── ECommerceAPI/
│   ├── Controllers/
│   │   ├── V1/
│   │   │   ├── ProductsController.cs
│   │   │   ├── OrdersController.cs
│   │   │   ├── UsersController.cs
│   │   │   └── CartController.cs
│   │   ├── V2/
│   │   │   ├── ProductsController.cs
│   │   │   └── OrdersController.cs
│   │   └── AuthController.cs
│   ├── Models/
│   │   ├── Entities/
│   │   ├── DTOs/
│   │   └── Requests/
│   ├── Services/
│   │   ├── Interfaces/
│   │   └── Implementations/
│   ├── Repositories/
│   │   ├── Interfaces/
│   │   └── Implementations/
│   ├── Middleware/
│   ├── Filters/
│   ├── Validators/
│   ├── Data/
│   └── Program.cs
├── ECommerceAPI.Tests/
│   ├── Unit/
│   ├── Integration/
│   └── Load/
└── ECommerceAPI.sln
```

---

## Phase 1: Project Setup and Core Models (60 minutes)

### TODO: Create Solution and Projects

```bash
# Create solution
dotnet new sln -n ECommerceAPI

# Create API project
dotnet new webapi -n ECommerceAPI
dotnet sln add ECommerceAPI/ECommerceAPI.csproj

# Create test project
dotnet new xunit -n ECommerceAPI.Tests
dotnet sln add ECommerceAPI.Tests/ECommerceAPI.Tests.csproj
dotnet add ECommerceAPI.Tests/ECommerceAPI.Tests.csproj reference ECommerceAPI/ECommerceAPI.csproj

# Add required packages to API project
cd ECommerceAPI
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.InMemory
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package FluentValidation.AspNetCore
dotnet add package Swashbuckle.AspNetCore
dotnet add package Microsoft.AspNetCore.Mvc.Versioning
dotnet add package Microsoft.AspNetCore.Mvc.Versioning.ApiExplorer
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
dotnet add package BCrypt.Net-Next

# Add packages to test project
cd ../ECommerceAPI.Tests
dotnet add package Moq
dotnet add package FluentAssertions
dotnet add package Microsoft.AspNetCore.Mvc.Testing
```

### TODO: Define Core Entities

```csharp
// Models/Entities/Product.cs
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public string Sku { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int CategoryId { get; set; }
    public Category? Category { get; set; }
    public int Stock { get; set; }
    public bool IsActive { get; set; }
    public List<string> Tags { get; set; } = new();
    public List<ProductImage> Images { get; set; } = new();
    public List<Review> Reviews { get; set; } = new();
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
}

// Models/Entities/Category.cs
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public List<Product> Products { get; set; } = new();
}

// Models/Entities/Order.cs
public class Order
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public User? User { get; set; }
    public List<OrderItem> Items { get; set; } = new();
    public decimal Subtotal { get; set; }
    public decimal Tax { get; set; }
    public decimal Shipping { get; set; }
    public decimal Total { get; set; }
    public OrderStatus Status { get; set; }
    public Address ShippingAddress { get; set; } = null!;
    public Address BillingAddress { get; set; } = null!;
    public Payment? Payment { get; set; }
    public DateTime OrderDate { get; set; }
    public DateTime? ShippedDate { get; set; }
    public DateTime? DeliveredDate { get; set; }
    public string? TrackingNumber { get; set; }
}

public enum OrderStatus
{
    Pending,
    PaymentReceived,
    Processing,
    Shipped,
    Delivered,
    Cancelled,
    Refunded
}

// Models/Entities/OrderItem.cs
public class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public Order? Order { get; set; }
    public int ProductId { get; set; }
    public Product? Product { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal Subtotal => Quantity * UnitPrice;
}

// Models/Entities/User.cs
public class User
{
    public int Id { get; set; }
    public string Email { get; set; } = string.Empty;
    public string Username { get; set; } = string.Empty;
    public string PasswordHash { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Role { get; set; } = "Customer";
    public List<Address> Addresses { get; set; } = new();
    public List<Order> Orders { get; set; } = new();
    public ShoppingCart? Cart { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? LastLoginAt { get; set; }
    public bool IsActive { get; set; }
}

// Models/Entities/ShoppingCart.cs
public class ShoppingCart
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public User? User { get; set; }
    public List<CartItem> Items { get; set; } = new();
    public DateTime UpdatedAt { get; set; }
}

// Models/Entities/CartItem.cs
public class CartItem
{
    public int Id { get; set; }
    public int CartId { get; set; }
    public ShoppingCart? Cart { get; set; }
    public int ProductId { get; set; }
    public Product? Product { get; set; }
    public int Quantity { get; set; }
    public DateTime AddedAt { get; set; }
}

// Models/Entities/Payment.cs
public class Payment
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public Order? Order { get; set; }
    public decimal Amount { get; set; }
    public PaymentMethod Method { get; set; }
    public PaymentStatus Status { get; set; }
    public string TransactionId { get; set; } = string.Empty;
    public DateTime ProcessedAt { get; set; }
}

public enum PaymentMethod
{
    CreditCard,
    DebitCard,
    PayPal,
    BankTransfer
}

public enum PaymentStatus
{
    Pending,
    Completed,
    Failed,
    Refunded
}

// Models/Entities/Address.cs
public class Address
{
    public int Id { get; set; }
    public string Street { get; set; } = string.Empty;
    public string City { get; set; } = string.Empty;
    public string State { get; set; } = string.Empty;
    public string ZipCode { get; set; } = string.Empty;
    public string Country { get; set; } = string.Empty;
    public bool IsDefault { get; set; }
}

// TODO: Add remaining entities (Review, ProductImage, etc.)
```

### TODO: Create DbContext

```csharp
// Data/ApplicationDbContext.cs
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }
    
    public DbSet<Product> Products { get; set; }
    public DbSet<Category> Categories { get; set; }
    public DbSet<Order> Orders { get; set; }
    public DbSet<OrderItem> OrderItems { get; set; }
    public DbSet<User> Users { get; set; }
    public DbSet<ShoppingCart> ShoppingCarts { get; set; }
    public DbSet<CartItem> CartItems { get; set; }
    public DbSet<Payment> Payments { get; set; }
    public DbSet<Address> Addresses { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);
        
        // TODO: Configure entity relationships and constraints
        
        modelBuilder.Entity<Product>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.Property(e => e.Name).IsRequired().HasMaxLength(200);
            entity.Property(e => e.Sku).IsRequired().HasMaxLength(50);
            entity.HasIndex(e => e.Sku).IsUnique();
            entity.Property(e => e.Price).HasColumnType("decimal(18,2)");
            
            entity.HasOne(e => e.Category)
                  .WithMany(c => c.Products)
                  .HasForeignKey(e => e.CategoryId);
        });
        
        modelBuilder.Entity<Order>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.Property(e => e.Total).HasColumnType("decimal(18,2)");
            
            entity.HasOne(e => e.User)
                  .WithMany(u => u.Orders)
                  .HasForeignKey(e => e.UserId);
            
            entity.OwnsOne(e => e.ShippingAddress);
            entity.OwnsOne(e => e.BillingAddress);
        });
        
        // TODO: Configure remaining entities
        
        // Seed data
        SeedData(modelBuilder);
    }
    
    private void SeedData(ModelBuilder modelBuilder)
    {
        // TODO: Add seed data for testing
        modelBuilder.Entity<Category>().HasData(
            new Category { Id = 1, Name = "Electronics", Description = "Electronic devices" },
            new Category { Id = 2, Name = "Clothing", Description = "Apparel and accessories" },
            new Category { Id = 3, Name = "Books", Description = "Books and publications" }
        );
        
        modelBuilder.Entity<Product>().HasData(
            new Product
            {
                Id = 1,
                Name = "Laptop Pro 15",
                Description = "High-performance laptop",
                Sku = "LAP001",
                Price = 1299.99m,
                CategoryId = 1,
                Stock = 50,
                IsActive = true,
                CreatedAt = DateTime.UtcNow
            },
            new Product
            {
                Id = 2,
                Name = "Wireless Mouse",
                Description = "Ergonomic wireless mouse",
                Sku = "MOU001",
                Price = 29.99m,
                CategoryId = 1,
                Stock = 200,
                IsActive = true,
                CreatedAt = DateTime.UtcNow
            }
        );
    }
}
```

---

## Phase 2: Authentication & Authorization (90 minutes)

### TODO: Implement Authentication Service

```csharp
// Services/Interfaces/IAuthService.cs
public interface IAuthService
{
    Task<AuthResponse> RegisterAsync(RegisterRequest request);
    Task<AuthResponse> LoginAsync(LoginRequest request);
    Task<AuthResponse> RefreshTokenAsync(string refreshToken);
    Task<bool> ValidateTokenAsync(string token);
}

// Services/Implementations/AuthService.cs
public class AuthService : IAuthService
{
    private readonly IUserRepository _userRepository;
    private readonly IConfiguration _configuration;
    private readonly ILogger<AuthService> _logger;
    
    public AuthService(
        IUserRepository userRepository,
        IConfiguration configuration,
        ILogger<AuthService> logger)
    {
        _userRepository = userRepository;
        _configuration = configuration;
        _logger = logger;
    }
    
    public async Task<AuthResponse> RegisterAsync(RegisterRequest request)
    {
        // TODO: Implement user registration
        // 1. Check if user exists
        // 2. Hash password
        // 3. Create user
        // 4. Generate JWT token
        // 5. Return response
        
        throw new NotImplementedException();
    }
    
    public async Task<AuthResponse> LoginAsync(LoginRequest request)
    {
        // TODO: Implement user login
        throw new NotImplementedException();
    }
    
    // TODO: Implement remaining methods
}

// Controllers/AuthController.cs
[ApiController]
[Route("api/[controller]")]
[ApiVersion("1.0")]
public class AuthController : ControllerBase
{
    private readonly IAuthService _authService;
    
    public AuthController(IAuthService authService)
    {
        _authService = authService;
    }
    
    /// <summary>
    /// Register a new user
    /// </summary>
    [HttpPost("register")]
    [ProducesResponseType(typeof(AuthResponse), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<AuthResponse>> Register(RegisterRequest request)
    {
        // TODO: Implement registration
        throw new NotImplementedException();
    }
    
    /// <summary>
    /// Authenticate user and get JWT token
    /// </summary>
    [HttpPost("login")]
    [ProducesResponseType(typeof(AuthResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status401Unauthorized)]
    public async Task<ActionResult<AuthResponse>> Login(LoginRequest request)
    {
        // TODO: Implement login
        throw new NotImplementedException();
    }
    
    // TODO: Add refresh token endpoint
}
```

### TODO: Configure JWT Authentication

```csharp
// Program.cs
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
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Secret"]!))
        };
    });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"));
    options.AddPolicy("ManagerOrAdmin", policy => policy.RequireRole("Admin", "Manager"));
});
```

---

## Phase 3: Product Management API (90 minutes)

### TODO: Implement Product Repository

```csharp
// Repositories/Interfaces/IProductRepository.cs
public interface IProductRepository
{
    Task<IEnumerable<Product>> GetAllAsync();
    Task<Product?> GetByIdAsync(int id);
    Task<Product> AddAsync(Product product);
    Task<Product?> UpdateAsync(Product product);
    Task<bool> DeleteAsync(int id);
    Task<PagedResult<Product>> SearchAsync(ProductSearchCriteria criteria);
    Task<bool> SkuExistsAsync(string sku);
}

// Repositories/Implementations/ProductRepository.cs
public class ProductRepository : IProductRepository
{
    private readonly ApplicationDbContext _context;
    
    public ProductRepository(ApplicationDbContext context)
    {
        _context = context;
    }
    
    public async Task<IEnumerable<Product>> GetAllAsync()
    {
        return await _context.Products
            .AsNoTracking()
            .Include(p => p.Category)
            .Where(p => p.IsActive)
            .ToListAsync();
    }
    
    // TODO: Implement remaining methods
}
```

### TODO: Implement Product Service with Caching

```csharp
// Services/Interfaces/IProductService.cs
public interface IProductService
{
    Task<IEnumerable<ProductResponse>> GetAllAsync();
    Task<ProductResponse?> GetByIdAsync(int id);
    Task<ProductResponse> CreateAsync(CreateProductRequest request);
    Task<ProductResponse?> UpdateAsync(int id, UpdateProductRequest request);
    Task<bool> DeleteAsync(int id);
    Task<PagedResult<ProductResponse>> SearchAsync(ProductSearchCriteria criteria);
}

// Services/Implementations/ProductService.cs
public class ProductService : IProductService
{
    private readonly IProductRepository _repository;
    private readonly IDistributedCacheService _cache;
    private readonly ILogger<ProductService> _logger;
    
    public ProductService(
        IProductRepository repository,
        IDistributedCacheService cache,
        ILogger<ProductService> logger)
    {
        _repository = repository;
        _cache = cache;
        _logger = logger;
    }
    
    public async Task<IEnumerable<ProductResponse>> GetAllAsync()
    {
        // TODO: Implement with caching
        throw new NotImplementedException();
    }
    
    // TODO: Implement remaining methods
}
```

### TODO: Implement Product Controllers (V1 and V2)

```csharp
// Controllers/V1/ProductsController.cs
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
public class ProductsV1Controller : ControllerBase
{
    private readonly IProductService _productService;
    
    public ProductsV1Controller(IProductService productService)
    {
        _productService = productService;
    }
    
    /// <summary>
    /// Get all products (V1 - Simple response)
    /// </summary>
    [HttpGet]
    [ResponseCache(Duration = 60)]
    [ProducesResponseType(typeof(IEnumerable<ProductResponse>), StatusCodes.Status200OK)]
    public async Task<ActionResult<IEnumerable<ProductResponse>>> GetAll()
    {
        // TODO: Implement
        throw new NotImplementedException();
    }
    
    // TODO: Implement remaining V1 endpoints
}

// Controllers/V2/ProductsController.cs
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("2.0")]
public class ProductsV2Controller : ControllerBase
{
    // TODO: Implement V2 endpoints with enhanced features
    // - Pagination
    // - Advanced filtering
    // - Includes related data
    // - HATEOAS links
}
```

### TODO: Implement Validators

```csharp
// Validators/CreateProductRequestValidator.cs
public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    private readonly IProductRepository _repository;
    
    public CreateProductRequestValidator(IProductRepository repository)
    {
        _repository = repository;
        
        RuleFor(x => x.Name)
            .NotEmpty()
            .Length(3, 200);
        
        RuleFor(x => x.Sku)
            .NotEmpty()
            .Length(3, 50)
            .MustAsync(BeUniqueSku)
            .WithMessage("SKU already exists");
        
        RuleFor(x => x.Price)
            .GreaterThan(0)
            .LessThan(1000000);
        
        RuleFor(x => x.Stock)
            .GreaterThanOrEqualTo(0);
        
        // TODO: Add more validation rules
    }
    
    private async Task<bool> BeUniqueSku(string sku, CancellationToken cancellationToken)
    {
        return !await _repository.SkuExistsAsync(sku);
    }
}
```

---

## Phase 4: Order Management (75 minutes)

### TODO: Implement Order Service

```csharp
// Services/Interfaces/IOrderService.cs
public interface IOrderService
{
    Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request, int userId);
    Task<OrderResponse?> GetOrderAsync(int orderId, int userId);
    Task<IEnumerable<OrderResponse>> GetUserOrdersAsync(int userId);
    Task<OrderResponse?> UpdateOrderStatusAsync(int orderId, OrderStatus status);
    Task<bool> CancelOrderAsync(int orderId, int userId);
}

// Services/Implementations/OrderService.cs
public class OrderService : IOrderService
{
    private readonly IOrderRepository _orderRepository;
    private readonly IProductRepository _productRepository;
    private readonly IPaymentService _paymentService;
    private readonly ILogger<OrderService> _logger;
    
    public OrderService(
        IOrderRepository orderRepository,
        IProductRepository productRepository,
        IPaymentService paymentService,
        ILogger<OrderService> logger)
    {
        _orderRepository = orderRepository;
        _productRepository = productRepository;
        _paymentService = paymentService;
        _logger = logger;
    }
    
    public async Task<OrderResponse> CreateOrderAsync(CreateOrderRequest request, int userId)
    {
        // TODO: Implement order creation workflow
        // 1. Validate inventory
        // 2. Calculate totals
        // 3. Create order
        // 4. Process payment
        // 5. Reserve inventory
        // 6. Return order response
        
        throw new NotImplementedException();
    }
    
    // TODO: Implement remaining methods
}
```

### TODO: Implement Orders Controller

```csharp
// Controllers/V1/OrdersController.cs
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
[Authorize]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;
    
    public OrdersController(IOrderService orderService)
    {
        _orderService = orderService;
    }
    
    /// <summary>
    /// Create a new order
    /// </summary>
    [HttpPost]
    [ProducesResponseType(typeof(OrderResponse), StatusCodes.Status201Created)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<OrderResponse>> CreateOrder(CreateOrderRequest request)
    {
        var userId = GetUserId();
        var order = await _orderService.CreateOrderAsync(request, userId);
        return CreatedAtAction(nameof(GetOrder), new { id = order.Id }, order);
    }
    
    /// <summary>
    /// Get order by ID
    /// </summary>
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(OrderResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<OrderResponse>> GetOrder(int id)
    {
        var userId = GetUserId();
        var order = await _orderService.GetOrderAsync(id, userId);
        
        if (order == null)
            return NotFound();
        
        return Ok(order);
    }
    
    /// <summary>
    /// Get current user's orders
    /// </summary>
    [HttpGet("my-orders")]
    [ProducesResponseType(typeof(IEnumerable<OrderResponse>), StatusCodes.Status200OK)]
    public async Task<ActionResult<IEnumerable<OrderResponse>>> GetMyOrders()
    {
        var userId = GetUserId();
        var orders = await _orderService.GetUserOrdersAsync(userId);
        return Ok(orders);
    }
    
    /// <summary>
    /// Update order status (Admin/Manager only)
    /// </summary>
    [HttpPatch("{id}/status")]
    [Authorize(Policy = "ManagerOrAdmin")]
    [ProducesResponseType(typeof(OrderResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<OrderResponse>> UpdateOrderStatus(
        int id,
        [FromBody] UpdateOrderStatusRequest request)
    {
        var order = await _orderService.UpdateOrderStatusAsync(id, request.Status);
        
        if (order == null)
            return NotFound();
        
        return Ok(order);
    }
    
    /// <summary>
    /// Cancel order
    /// </summary>
    [HttpPost("{id}/cancel")]
    [ProducesResponseType(StatusCodes.Status204NoContent)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<ActionResult> CancelOrder(int id)
    {
        var userId = GetUserId();
        var result = await _orderService.CancelOrderAsync(id, userId);
        
        if (!result)
            return NotFound();
        
        return NoContent();
    }
    
    private int GetUserId()
    {
        var userIdClaim = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        return int.Parse(userIdClaim ?? "0");
    }
}
```

---

## Phase 5: Shopping Cart (45 minutes)

### TODO: Implement Cart Service

```csharp
// Services/Interfaces/ICartService.cs
public interface ICartService
{
    Task<CartResponse> GetCartAsync(int userId);
    Task<CartResponse> AddItemAsync(int userId, AddCartItemRequest request);
    Task<CartResponse> UpdateItemAsync(int userId, int itemId, int quantity);
    Task<CartResponse> RemoveItemAsync(int userId, int itemId);
    Task ClearCartAsync(int userId);
}

// TODO: Implement CartService
```

### TODO: Implement Cart Controller

```csharp
// Controllers/V1/CartController.cs
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
[Authorize]
public class CartController : ControllerBase
{
    private readonly ICartService _cartService;
    
    public CartController(ICartService cartService)
    {
        _cartService = cartService;
    }
    
    /// <summary>
    /// Get current user's cart
    /// </summary>
    [HttpGet]
    [ResponseCache(Duration = 0, NoStore = true)]
    [ProducesResponseType(typeof(CartResponse), StatusCodes.Status200OK)]
    public async Task<ActionResult<CartResponse>> GetCart()
    {
        var userId = GetUserId();
        var cart = await _cartService.GetCartAsync(userId);
        return Ok(cart);
    }
    
    /// <summary>
    /// Add item to cart
    /// </summary>
    [HttpPost("items")]
    [ProducesResponseType(typeof(CartResponse), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
    public async Task<ActionResult<CartResponse>> AddItem(AddCartItemRequest request)
    {
        var userId = GetUserId();
        var cart = await _cartService.AddItemAsync(userId, request);
        return Ok(cart);
    }
    
    // TODO: Implement update, remove, clear endpoints
    
    private int GetUserId()
    {
        var userIdClaim = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        return int.Parse(userIdClaim ?? "0");
    }
}
```

---

## Phase 6: Middleware, Filters & Error Handling (60 minutes)

### TODO: Implement Global Exception Handler

```csharp
// Middleware/GlobalExceptionHandlerMiddleware.cs
public class GlobalExceptionHandlerMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<GlobalExceptionHandlerMiddleware> _logger;
    private readonly IHostEnvironment _env;
    
    public GlobalExceptionHandlerMiddleware(
        RequestDelegate next,
        ILogger<GlobalExceptionHandlerMiddleware> logger,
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
            _logger.LogError(ex, "Unhandled exception occurred");
            await HandleExceptionAsync(context, ex);
        }
    }
    
    private async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        var response = context.Response;
        response.ContentType = "application/json";
        
        var errorResponse = new ErrorResponse
        {
            TraceId = context.TraceIdentifier
        };
        
        switch (exception)
        {
            case ValidationException validationException:
                response.StatusCode = StatusCodes.Status400BadRequest;
                errorResponse.Code = "VALIDATION_ERROR";
                errorResponse.Message = "Validation failed";
                errorResponse.Details = validationException.Errors.ToDictionary(
                    e => e.PropertyName,
                    e => (object)e.ErrorMessage);
                break;
            
            case NotFoundException notFoundException:
                response.StatusCode = StatusCodes.Status404NotFound;
                errorResponse.Code = "NOT_FOUND";
                errorResponse.Message = notFoundException.Message;
                break;
            
            case UnauthorizedAccessException:
                response.StatusCode = StatusCodes.Status401Unauthorized;
                errorResponse.Code = "UNAUTHORIZED";
                errorResponse.Message = "Unauthorized access";
                break;
            
            default:
                response.StatusCode = StatusCodes.Status500InternalServerError;
                errorResponse.Code = "INTERNAL_ERROR";
                errorResponse.Message = _env.IsDevelopment()
                    ? exception.Message
                    : "An error occurred processing your request";
                
                if (_env.IsDevelopment())
                {
                    errorResponse.Details = new Dictionary<string, object>
                    {
                        { "stackTrace", exception.StackTrace ?? "" }
                    };
                }
                break;
        }
        
        await response.WriteAsJsonAsync(errorResponse);
    }
}
```

### TODO: Implement Request Logging Middleware

```csharp
// Middleware/RequestLoggingMiddleware.cs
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
        var requestId = Guid.NewGuid().ToString();
        context.Items["RequestId"] = requestId;
        
        _logger.LogInformation(
            "Incoming request: {Method} {Path} {QueryString}",
            context.Request.Method,
            context.Request.Path,
            context.Request.QueryString);
        
        var sw = System.Diagnostics.Stopwatch.StartNew();
        
        await _next(context);
        
        sw.Stop();
        
        _logger.LogInformation(
            "Completed request: {Method} {Path} {StatusCode} in {ElapsedMs}ms",
            context.Request.Method,
            context.Request.Path,
            context.Response.StatusCode,
            sw.ElapsedMilliseconds);
        
        context.Response.Headers.Add("X-Request-ID", requestId);
        context.Response.Headers.Add("X-Processing-Time", sw.ElapsedMilliseconds.ToString());
    }
}
```

### TODO: Implement Rate Limiting Middleware

```csharp
// Middleware/RateLimitingMiddleware.cs
// TODO: Implement rate limiting based on user/IP
```

---

## Phase 7: Testing (60 minutes)

### TODO: Unit Tests

```csharp
// Tests/Unit/Services/ProductServiceTests.cs
public class ProductServiceTests
{
    private readonly Mock<IProductRepository> _mockRepository;
    private readonly Mock<IDistributedCacheService> _mockCache;
    private readonly Mock<ILogger<ProductService>> _mockLogger;
    private readonly ProductService _service;
    
    public ProductServiceTests()
    {
        _mockRepository = new Mock<IProductRepository>();
        _mockCache = new Mock<IDistributedCacheService>();
        _mockLogger = new Mock<ILogger<ProductService>>();
        _service = new ProductService(_mockRepository.Object, _mockCache.Object, _mockLogger.Object);
    }
    
    [Fact]
    public async Task GetAllAsync_ShouldReturnCachedProducts_WhenCacheHit()
    {
        // Arrange
        var cachedProducts = new List<Product>
        {
            new Product { Id = 1, Name = "Test Product" }
        };
        
        _mockCache
            .Setup(c => c.GetAsync<List<Product>>(It.IsAny<string>(), default))
            .ReturnsAsync(cachedProducts);
        
        // Act
        var result = await _service.GetAllAsync();
        
        // Assert
        result.Should().HaveCount(1);
        _mockRepository.Verify(r => r.GetAllAsync(), Times.Never);
    }
    
    // TODO: Add more unit tests
}
```

### TODO: Integration Tests

```csharp
// Tests/Integration/ProductsIntegrationTests.cs
public class ProductsIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;
    private readonly HttpClient _client;
    
    public ProductsIntegrationTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory;
        _client = factory.CreateClient();
    }
    
    [Fact]
    public async Task GetProducts_ReturnsSuccessStatusCode()
    {
        // Act
        var response = await _client.GetAsync("/api/v1/products");
        
        // Assert
        response.EnsureSuccessStatusCode();
    }
    
    // TODO: Add more integration tests
}
```

---

## Phase 8: Documentation & Final Configuration (60 minutes)

### TODO: Configure Swagger

```csharp
// Program.cs
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Version = "v1",
        Title = "E-Commerce API",
        Description = "A comprehensive e-commerce API with authentication, products, orders, and cart management",
        Contact = new OpenApiContact
        {
            Name = "API Support",
            Email = "support@ecommerce.com"
        }
    });
    
    // Add JWT authentication
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Description = "JWT Authorization header using the Bearer scheme.",
        Name = "Authorization",
        In = ParameterLocation.Header,
        Type = SecuritySchemeType.ApiKey,
        Scheme = "Bearer"
    });
    
    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });
    
    // Include XML comments
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    options.IncludeXmlComments(xmlPath);
});
```

### TODO: Complete Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services
builder.Services.AddControllers();
builder.Services.AddApiVersioning(/* configuration */);
builder.Services.AddAuthentication(/* JWT configuration */);
builder.Services.AddAuthorization();

// Database
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseInMemoryDatabase("ECommerceDb"));

// Caching
builder.Services.AddMemoryCache();
builder.Services.AddStackExchangeRedisCache(/* Redis configuration */);

// Register services
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddScoped<ICartService, CartService>();
builder.Services.AddScoped<IAuthService, AuthService>();

// Register repositories
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IUserRepository, UserRepository>();

// Add Swagger
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Configure middleware pipeline
app.UseMiddleware<GlobalExceptionHandlerMiddleware>();
app.UseMiddleware<RequestLoggingMiddleware>();
app.UseMiddleware<RateLimitingMiddleware>();

app.UseSwagger();
app.UseSwaggerUI();

app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();

app.Run();
```

---

## Deliverables

### Required Files

1. **Complete API Implementation**
   - All controllers (Products, Orders, Cart, Auth)
   - All services and repositories
   - Entity models and DTOs
   - Validators
   - Middleware
   - Filters

2. **Tests**
   - Unit tests (80%+ coverage)
   - Integration tests
   - Test documentation

3. **Documentation**
   - Swagger/OpenAPI documentation
   - README.md with:
     - Project overview
     - Setup instructions
     - API usage examples
     - Architecture diagram
     - Authentication guide
   - API endpoint documentation

4. **Configuration Files**
   - appsettings.json
   - appsettings.Development.json
   - .gitignore

### Optional Enhancements

1. Docker support (Dockerfile, docker-compose.yml)
2. CI/CD pipeline configuration
3. Performance benchmarks
4. Load test scripts
5. Postman collection

---

## Evaluation Criteria

- **Functionality (40%)**
  - All endpoints working correctly
  - Proper error handling
  - Business logic implementation

- **Code Quality (30%)**
  - Clean code principles
  - SOLID principles
  - Proper separation of concerns
  - Consistent coding style

- **Testing (15%)**
  - Test coverage
  - Test quality
  - Integration tests

- **Documentation (10%)**
  - API documentation
  - Code comments
  - README completeness

- **Performance (5%)**
  - Response times
  - Caching effectiveness
  - Query optimization

---

## Bonus Challenges

1. **Advanced Features**
   - Implement product reviews and ratings
   - Add wishlist functionality
   - Implement order tracking with real-time updates
   - Add email notifications

2. **Security**
   - Implement 2FA
   - Add API rate limiting per user
   - Implement CORS properly
   - Add security headers

3. **Performance**
   - Implement Redis caching
   - Add response compression
   - Optimize database queries with indexes
   - Implement CDN for static assets

4. **DevOps**
   - Create Docker containers
   - Add health checks
   - Implement logging with Serilog
   - Add application insights

5. **Advanced Patterns**
   - Implement CQRS pattern
   - Add event sourcing
   - Implement saga pattern for orders
   - Add API gateway pattern

---

## Summary

This comprehensive project integrates all concepts learned:
- RESTful API design
- Authentication & authorization
- Data validation
- Caching strategies
- Performance optimization
- Testing
- API versioning
- Documentation
- Error handling
- Middleware & filters
- Dependency injection
- Repository pattern

**Total Time**: 480 minutes (8 hours)

Good luck building your e-commerce API!
