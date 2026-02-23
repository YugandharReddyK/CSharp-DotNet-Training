# Quick Reference Guide for Interns

## C# Syntax Quick Reference

### Variables and Types
```csharp
// Explicit typing
int age = 25;
string name = "Alice";
decimal price = 99.99m;

// Type inference
var message = "Hello";  // string
var count = 10;         // int

// Nullable types
int? nullableAge = null;
string? nullableName = null;

// Constants
const double PI = 3.14159;
readonly string ID = Guid.NewGuid().ToString();
```

### String Operations
```csharp
// Interpolation
string msg = $"Hello, {name}! You are {age} years old.";

// Formatting
$"{price:C}"      // $99.99 (currency)
$"{price:F2}"     // 99.99 (2 decimals)
$"{date:yyyy-MM-dd}"  // 2026-02-24

// Common methods
text.ToUpper(), .ToLower(), .Trim()
text.Contains("word"), .StartsWith("H"), .EndsWith("!")
text.Split(','), string.Join(", ", array)
text.Replace("old", "new")
```

### Collections
```csharp
// List
List<int> numbers = new() { 1, 2, 3 };
numbers.Add(4);
numbers.Remove(2);
numbers.Count

// Dictionary
Dictionary<string, int> ages = new();
ages["Alice"] = 30;
ages.TryGetValue("Alice", out int age);
ages.ContainsKey("Alice");

// Array
int[] arr = new int[5];
int[] arr2 = { 1, 2, 3 };
```

### Control Flow
```csharp
// If statement
if (condition) { }
else if (condition) { }
else { }

// Switch expression (modern)
var result = value switch
{
    1 => "One",
    2 => "Two",
    >= 3 and <= 10 => "Three to Ten",
    _ => "Other"
};

// Loops
foreach (var item in collection) { }
for (int i = 0; i < 10; i++) { }
while (condition) { }
```

### Methods
```csharp
// Standard method
public int Add(int a, int b)
{
    return a + b;
}

// Expression-bodied
public int Add(int a, int b) => a + b;

// Optional parameters
public void Greet(string name, string greeting = "Hello") { }

// ref/out parameters
public void Modify(ref int value) { value++; }
public bool TryParse(string input, out int result) { }
```

### Classes and Objects
```csharp
// Class definition
public class Person
{
    // Auto-property
    public string Name { get; set; }
    
    // Property with validation
    private int age;
    public int Age
    {
        get => age;
        set => age = value >= 0 ? value : throw new ArgumentException();
    }
    
    // Constructor
    public Person(string name)
    {
        Name = name;
    }
}

// Object creation
Person person = new Person("Alice") { Age = 30 };
// or
Person person = new("Alice") { Age = 30 };  // Target-typed new
```

### LINQ
```csharp
var numbers = new List<int> { 1, 2, 3, 4, 5 };

// Filtering
var evens = numbers.Where(n => n % 2 == 0);

// Projection
var squared = numbers.Select(n => n * n);

// Aggregation
var sum = numbers.Sum();
var max = numbers.Max();
var avg = numbers.Average();

// Ordering
var sorted = numbers.OrderBy(n => n);
var descending = numbers.OrderByDescending(n => n);

// Grouping
var grouped = items.GroupBy(i => i.Category);

// Any/All
bool hasEvens = numbers.Any(n => n % 2 == 0);
bool allPositive = numbers.All(n => n > 0);
```

---

## Web API Quick Reference

### Controller Template
```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    // GET api/products
    [HttpGet]
    public ActionResult<IEnumerable<Product>> GetAll()
    {
        return Ok(products);
    }
    
    // GET api/products/1
    [HttpGet("{id}")]
    public ActionResult<Product> GetById(int id)
    {
        var product = FindProduct(id);
        return product == null ? NotFound() : Ok(product);
    }
    
    // POST api/products
    [HttpPost]
    public ActionResult<Product> Create(Product product)
    {
        // Save product
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }
    
    // PUT api/products/1
    [HttpPut("{id}")]
    public ActionResult Update(int id, Product product)
    {
        // Update product
        return NoContent();
    }
    
    // DELETE api/products/1
    [HttpDelete("{id}")]
    public ActionResult Delete(int id)
    {
        // Delete product
        return NoContent();
    }
}
```

### HTTP Status Codes
```csharp
// Success
Ok(data)              // 200
Created(uri, data)    // 201
NoContent()           // 204

// Client Errors
BadRequest()          // 400
Unauthorized()        // 401
Forbidden()           // 403
NotFound()            // 404
Conflict()            // 409

// Server Error
StatusCode(500)       // 500
```

---

## Entity Framework Core Quick Reference

### DbContext
```csharp
public class AppDbContext : DbContext
{
    public DbSet<Product> Products { get; set; }
    public DbSet<Category> Categories { get; set; }
    
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Configure entities
        modelBuilder.Entity<Product>()
            .HasOne(p => p.Category)
            .WithMany(c => c.Products)
            .HasForeignKey(p => p.CategoryId);
    }
}
```

### CRUD Operations
```csharp
// Create
var product = new Product { Name = "Laptop" };
context.Products.Add(product);
await context.SaveChangesAsync();

// Read
var product = await context.Products.FindAsync(id);
var products = await context.Products.ToListAsync();

// Update
var product = await context.Products.FindAsync(id);
product.Name = "Updated";
await context.SaveChangesAsync();

// Delete
var product = await context.Products.FindAsync(id);
context.Products.Remove(product);
await context.SaveChangesAsync();
```

### Queries
```csharp
// Basic query
var products = await context.Products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .ToListAsync();

// Eager loading
var products = await context.Products
    .Include(p => p.Category)
    .ToListAsync();

// Projection
var productNames = await context.Products
    .Select(p => new { p.Id, p.Name })
    .ToListAsync();
```

### Migrations
```bash
# Create migration
dotnet ef migrations add InitialCreate

# Apply migration
dotnet ef database update

# Remove last migration
dotnet ef migrations remove
```

---

## Testing Quick Reference

### Unit Test Template (xUnit)
```csharp
public class CalculatorTests
{
    [Fact]
    public void Add_TwoNumbers_ReturnsSum()
    {
        // Arrange
        var calculator = new Calculator();
        
        // Act
        var result = calculator.Add(2, 3);
        
        // Assert
        Assert.Equal(5, result);
    }
    
    [Theory]
    [InlineData(2, 3, 5)]
    [InlineData(0, 0, 0)]
    [InlineData(-1, 1, 0)]
    public void Add_MultipleInputs_ReturnsCorrectSum(int a, int b, int expected)
    {
        var calculator = new Calculator();
        Assert.Equal(expected, calculator.Add(a, b));
    }
}
```

### Mocking (Moq)
```csharp
// Create mock
var mockRepo = new Mock<IProductRepository>();

// Setup behavior
mockRepo.Setup(r => r.GetById(1))
    .Returns(new Product { Id = 1, Name = "Test" });

// Use mock
var service = new ProductService(mockRepo.Object);
var product = service.GetProduct(1);

// Verify method was called
mockRepo.Verify(r => r.GetById(1), Times.Once);
```

---

## Common Patterns

### Dependency Injection
```csharp
// Register service
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddSingleton<ICacheService, CacheService>();
builder.Services.AddTransient<IEmailService, EmailService>();

// Inject in controller
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;
    
    public ProductsController(IProductService productService)
    {
        _productService = productService;
    }
}
```

### Repository Pattern
```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
}

public class Repository<T> : IRepository<T> where T : class
{
    private readonly DbContext _context;
    private readonly DbSet<T> _dbSet;
    
    public Repository(DbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }
    
    public async Task<T?> GetByIdAsync(int id)
    {
        return await _dbSet.FindAsync(id);
    }
    
    // ... other methods
}
```

### Async/Await
```csharp
// Always use async for I/O operations
public async Task<Product> GetProductAsync(int id)
{
    return await _context.Products.FindAsync(id);
}

// Controller action
[HttpGet("{id}")]
public async Task<ActionResult<Product>> GetProduct(int id)
{
    var product = await _productService.GetProductAsync(id);
    return product == null ? NotFound() : Ok(product);
}
```

---

## Best Practices Checklist

### Code Style
- [ ] Use PascalCase for classes, methods, properties
- [ ] Use camelCase for local variables, parameters
- [ ] Use meaningful names (avoid abbreviations)
- [ ] Keep methods small and focused
- [ ] Use `var` when type is obvious
- [ ] Always use braces for if/for/while

### API Design
- [ ] Use proper HTTP verbs
- [ ] Return appropriate status codes
- [ ] Use consistent naming (plural for collections)
- [ ] Validate input
- [ ] Handle errors gracefully
- [ ] Document with Swagger

### Database
- [ ] Use async methods
- [ ] Include navigation properties when needed
- [ ] Use migrations for schema changes
- [ ] Add indexes for queried columns
- [ ] Handle concurrency conflicts

### Testing
- [ ] Write tests for business logic
- [ ] Test edge cases
- [ ] Use descriptive test names
- [ ] Follow Arrange-Act-Assert pattern
- [ ] Mock external dependencies

---

## Useful Commands

```bash
# .NET CLI
dotnet new webapi -n ProjectName
dotnet build
dotnet run
dotnet test

# EF Core
dotnet ef migrations add MigrationName
dotnet ef database update
dotnet ef database drop

# Package Management
dotnet add package PackageName
dotnet restore

# Project Management
dotnet clean
dotnet publish -c Release
```

---

## Common Mistakes to Avoid

❌ **DON'T**:
- Use `ArrayList` or `Hashtable` (use generic collections)
- Forget `async`/`await` for I/O operations
- Catch exceptions without handling them
- Return `null` without checking
- Use `==` for string comparison (use `.Equals()` or `==` with null check)
- Create `DbContext` manually (use DI)

✅ **DO**:
- Use `List<T>` and `Dictionary<TKey, TValue>`
- Always use `async`/`await` in Web APIs
- Handle specific exceptions
- Use nullable reference types (`string?`)
- Use `string.Equals()` or proper null checks
- Inject `DbContext` through DI

---

## Resources Links

- **C# Documentation**: https://docs.microsoft.com/en-us/dotnet/csharp/
- **ASP.NET Core**: https://docs.microsoft.com/en-us/aspnet/core/
- **EF Core**: https://docs.microsoft.com/en-us/ef/core/
- **REST API Guidelines**: https://restfulapi.net/
- **HTTP Status Codes**: https://httpstatuses.com/

---

**Keep this guide handy for quick reference! 📖**
